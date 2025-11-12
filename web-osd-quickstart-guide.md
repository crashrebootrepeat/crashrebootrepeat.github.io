# Web-Based OSD Solution - Quick Start Implementation Guide

This guide provides practical steps and code examples to get you started building the web-based OSD solution.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Project Setup](#project-setup)
3. [Backend Implementation](#backend-implementation)
4. [Frontend Implementation](#frontend-implementation)
5. [PE Agent Implementation](#pe-agent-implementation)
6. [Testing](#testing)

---

## Prerequisites

### Development Environment

- **Windows Server 2019/2022** or **Windows 10/11 Pro** with Hyper-V
- **Windows ADK** (Assessment and Deployment Kit) for Windows 11
- **Visual Studio Code** or preferred IDE
- **Git** for version control
- **Docker Desktop** (optional, for containerized deployment)

### Software Requirements

- **Node.js 20 LTS** (or Python 3.11+ if using Python backend)
- **PostgreSQL 15+**
- **Redis 7+**
- **MinIO** (or AWS S3/Azure Blob Storage)

### Required Knowledge

- PowerShell scripting
- REST API development
- Basic web development (JavaScript/TypeScript)
- Windows deployment concepts (WIM, DISM, WinPE)

---

## Project Setup

### 1. Initialize Project Structure

```bash
mkdir web-osd-platform
cd web-osd-platform

# Create directory structure
mkdir -p {backend,frontend,pe-agent,scripts,storage}
mkdir -p backend/{api,services,models,utils}
mkdir -p frontend/{src,public}
mkdir -p pe-agent/{scripts,ui}
```

### 2. Backend Setup (Node.js + Express)

```bash
cd backend
npm init -y

# Install dependencies
npm install express cors body-parser dotenv
npm install pg redis ioredis
npm install axios node-fetch@2
npm install winston # logging
npm install bcrypt jsonwebtoken # auth
npm install socket.io # real-time updates
npm install bull # job queue
npm install multer # file uploads

# Dev dependencies
npm install --save-dev nodemon typescript @types/node @types/express
npm install --save-dev eslint prettier
```

Create `backend/tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "moduleResolution": "node"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

Create `backend/.env`:

```env
NODE_ENV=development
PORT=3000
API_VERSION=v1

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=web_osd
DB_USER=osd_admin
DB_PASSWORD=your_secure_password

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# Storage
STORAGE_TYPE=minio
MINIO_ENDPOINT=localhost
MINIO_PORT=9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=osd-storage

# Security
JWT_SECRET=your_jwt_secret_key_here
API_KEY=your_api_key_here

# Windows ADK
ADK_PATH=C:\\Program Files (x86)\\Windows Kits\\10\\Assessment and Deployment Kit
PE_WORKSPACE=C:\\WinPE_Workspace

# External APIs
UUP_DUMP_API=https://api.uupdump.net
```

### 3. Database Setup

Create `backend/database/schema.sql`:

```sql
-- Users and authentication
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);

-- OS Images catalog
CREATE TABLE os_images (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    version VARCHAR(100) NOT NULL,
    edition VARCHAR(100) NOT NULL,
    language VARCHAR(20) NOT NULL,
    build_number VARCHAR(50),
    file_path TEXT NOT NULL,
    file_size BIGINT,
    sha256_hash VARCHAR(64),
    download_date TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Driver packs
CREATE TABLE driver_packs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    manufacturer VARCHAR(100) NOT NULL,
    model VARCHAR(255) NOT NULL,
    os_version VARCHAR(100) NOT NULL,
    driver_version VARCHAR(100),
    file_path TEXT NOT NULL,
    file_size BIGINT,
    download_url TEXT,
    download_date TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- PE ISO builds
CREATE TABLE pe_builds (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    pe_version VARCHAR(50) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'queued',
    iso_path TEXT,
    iso_size BIGINT,
    config JSONB,
    error_message TEXT,
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP
);

-- Task sequences
CREATE TABLE task_sequences (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    version VARCHAR(50) DEFAULT '1.0',
    config JSONB NOT NULL,
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Devices
CREATE TABLE devices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    serial_number VARCHAR(255) UNIQUE NOT NULL,
    manufacturer VARCHAR(100),
    model VARCHAR(255),
    uuid VARCHAR(255),
    mac_address VARCHAR(17),
    last_seen TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Deployments
CREATE TABLE deployments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID REFERENCES devices(id),
    task_sequence_id UUID REFERENCES task_sequences(id),
    status VARCHAR(50) NOT NULL DEFAULT 'pending',
    current_task INTEGER DEFAULT 0,
    progress INTEGER DEFAULT 0,
    error_message TEXT,
    logs JSONB,
    variables JSONB,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Deployment logs
CREATE TABLE deployment_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deployment_id UUID REFERENCES deployments(id),
    task_id INTEGER,
    level VARCHAR(20) NOT NULL,
    message TEXT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create indexes
CREATE INDEX idx_deployments_device ON deployments(device_id);
CREATE INDEX idx_deployments_status ON deployments(status);
CREATE INDEX idx_deployment_logs_deployment ON deployment_logs(deployment_id);
CREATE INDEX idx_devices_serial ON devices(serial_number);
CREATE INDEX idx_os_images_version ON os_images(version, edition);
CREATE INDEX idx_driver_packs_model ON driver_packs(manufacturer, model);
```

Initialize database:

```bash
# Create database
createdb web_osd

# Run schema
psql -d web_osd -f backend/database/schema.sql
```

---

## Backend Implementation

### 1. Main Server (backend/src/server.ts)

```typescript
import express, { Application } from 'express';
import cors from 'cors';
import bodyParser from 'body-parser';
import dotenv from 'dotenv';
import { createServer } from 'http';
import { Server as SocketIOServer } from 'socket.io';
import { logger } from './utils/logger';
import { errorHandler } from './middleware/errorHandler';
import { authenticateJWT } from './middleware/auth';

// Import routes
import authRoutes from './api/routes/auth';
import isoRoutes from './api/routes/iso';
import contentRoutes from './api/routes/content';
import driverRoutes from './api/routes/drivers';
import taskSequenceRoutes from './api/routes/taskSequences';
import deploymentRoutes from './api/routes/deployments';
import deviceRoutes from './api/routes/devices';

dotenv.config();

const app: Application = express();
const httpServer = createServer(app);
const io = new SocketIOServer(httpServer, {
  cors: {
    origin: process.env.FRONTEND_URL || 'http://localhost:5173',
    methods: ['GET', 'POST']
  }
});

// Middleware
app.use(cors());
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: true }));

// Logging middleware
app.use((req, res, next) => {
  logger.info(`${req.method} ${req.path}`);
  next();
});

// Make io available to routes
app.set('io', io);

// Public routes
app.use('/api/v1/auth', authRoutes);

// Protected routes
app.use('/api/v1/iso', authenticateJWT, isoRoutes);
app.use('/api/v1/content', authenticateJWT, contentRoutes);
app.use('/api/v1/drivers', authenticateJWT, driverRoutes);
app.use('/api/v1/tasksequences', authenticateJWT, taskSequenceRoutes);
app.use('/api/v1/deployments', authenticateJWT, deploymentRoutes);
app.use('/api/v1/devices', deviceRoutes); // Uses API key auth

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

// Error handling
app.use(errorHandler);

// WebSocket connections
io.on('connection', (socket) => {
  logger.info(`Client connected: ${socket.id}`);

  socket.on('subscribe_deployment', (deploymentId: string) => {
    socket.join(`deployment:${deploymentId}`);
    logger.info(`Client ${socket.id} subscribed to deployment ${deploymentId}`);
  });

  socket.on('disconnect', () => {
    logger.info(`Client disconnected: ${socket.id}`);
  });
});

// Start server
const PORT = process.env.PORT || 3000;
httpServer.listen(PORT, () => {
  logger.info(`Server running on port ${PORT}`);
  logger.info(`Environment: ${process.env.NODE_ENV}`);
});

export { io };
```

### 2. Content Manager Service (backend/src/services/ContentManager.ts)

```typescript
import axios from 'axios';
import { exec } from 'child_process';
import { promisify } from 'util';
import path from 'path';
import fs from 'fs-extra';
import { logger } from '../utils/logger';
import { storageService } from './StorageService';

const execAsync = promisify(exec);

interface OSImageRequest {
  version: string;
  edition: string;
  language: string;
  architecture?: string;
}

interface UUPDumpBuild {
  uuid: string;
  title: string;
  build: string;
  arch: string;
  created: string;
}

export class ContentManager {
  private uupDumpAPI = process.env.UUP_DUMP_API || 'https://api.uupdump.net';
  private workspacePath = process.env.CONTENT_WORKSPACE || 'C:\\OSD_Workspace\\Content';

  constructor() {
    fs.ensureDirSync(this.workspacePath);
  }

  /**
   * Search for available Windows builds
   */
  async searchWindows(query: OSImageRequest): Promise<UUPDumpBuild[]> {
    try {
      const response = await axios.post(`${this.uupDumpAPI}/listid.php`, {
        search: query.version,
        sortByDate: 1
      });

      const builds = response.data.response.builds;

      // Filter by edition and language if specified
      return builds.filter((build: any) => {
        const matchesEdition = !query.edition || build.title.includes(query.edition);
        const matchesLang = !query.language || build.lang === query.language;
        const matchesArch = !query.architecture || build.arch === query.architecture;

        return matchesEdition && matchesLang && matchesArch;
      });
    } catch (error) {
      logger.error('Failed to search Windows builds:', error);
      throw new Error('Failed to search Windows builds');
    }
  }

  /**
   * Download Windows ESD from UUP Dump
   */
  async downloadWindows(buildId: string, outputName: string): Promise<string> {
    const buildPath = path.join(this.workspacePath, outputName);
    fs.ensureDirSync(buildPath);

    try {
      // Get download links from UUP Dump
      const response = await axios.post(`${this.uupDumpAPI}/get.php`, {
        id: buildId,
        pack: {
          edition: ['professional', 'enterprise'],
          language: ['en-us']
        }
      });

      const files = response.data.response.files;

      // Download files
      for (const [fileName, fileInfo] of Object.entries(files)) {
        const fileUrl = (fileInfo as any).url;
        const filePath = path.join(buildPath, fileName);

        logger.info(`Downloading ${fileName}...`);
        await this.downloadFile(fileUrl, filePath);
      }

      // Convert to ISO using UUP converter script
      logger.info('Converting UUP files to ISO...');
      const isoPath = await this.convertUUPtoISO(buildPath);

      // Extract install.wim from ISO
      logger.info('Extracting install.wim...');
      const wimPath = await this.extractWIMfromISO(isoPath);

      // Upload to storage
      await storageService.uploadFile(wimPath, `windows/${outputName}/install.wim`);

      return wimPath;
    } catch (error) {
      logger.error('Failed to download Windows:', error);
      throw error;
    }
  }

  /**
   * Download file with progress tracking
   */
  private async downloadFile(url: string, destination: string): Promise<void> {
    const writer = fs.createWriteStream(destination);

    const response = await axios({
      url,
      method: 'GET',
      responseType: 'stream'
    });

    response.data.pipe(writer);

    return new Promise((resolve, reject) => {
      writer.on('finish', resolve);
      writer.on('error', reject);
    });
  }

  /**
   * Convert UUP files to ISO
   */
  private async convertUUPtoISO(buildPath: string): Promise<string> {
    // This would use UUP Dump converter script
    // For now, simplified example
    const command = `powershell.exe -ExecutionPolicy Bypass -File "${path.join(buildPath, 'convert.ps1')}"`;

    try {
      const { stdout, stderr } = await execAsync(command);
      logger.info('UUP conversion output:', stdout);

      // Find generated ISO
      const files = await fs.readdir(buildPath);
      const isoFile = files.find(f => f.endsWith('.iso'));

      if (!isoFile) {
        throw new Error('ISO file not found after conversion');
      }

      return path.join(buildPath, isoFile);
    } catch (error) {
      logger.error('UUP conversion failed:', error);
      throw error;
    }
  }

  /**
   * Extract install.wim from ISO
   */
  private async extractWIMfromISO(isoPath: string): Promise<string> {
    const mountPoint = 'Z:';
    const wimPath = path.join(path.dirname(isoPath), 'install.wim');

    try {
      // Mount ISO
      await execAsync(`powershell.exe Mount-DiskImage -ImagePath "${isoPath}"`);

      // Wait for mount
      await new Promise(resolve => setTimeout(resolve, 2000));

      // Copy install.wim
      await fs.copy(`${mountPoint}\\sources\\install.wim`, wimPath);

      // Dismount ISO
      await execAsync(`powershell.exe Dismount-DiskImage -ImagePath "${isoPath}"`);

      return wimPath;
    } catch (error) {
      logger.error('Failed to extract WIM:', error);
      throw error;
    }
  }

  /**
   * Convert ESD to WIM
   */
  async convertESDtoWIM(esdPath: string): Promise<string> {
    const wimPath = esdPath.replace('.esd', '.wim');

    const command = `dism /export-image /SourceImageFile:"${esdPath}" /SourceIndex:1 /DestinationImageFile:"${wimPath}" /Compress:max /CheckIntegrity`;

    try {
      const { stdout, stderr } = await execAsync(command);
      logger.info('ESD to WIM conversion:', stdout);

      return wimPath;
    } catch (error) {
      logger.error('ESD to WIM conversion failed:', error);
      throw error;
    }
  }

  /**
   * Get OS image information
   */
  async getImageInfo(wimPath: string): Promise<any> {
    const command = `dism /Get-ImageInfo /ImageFile:"${wimPath}"`;

    try {
      const { stdout } = await execAsync(command);

      // Parse DISM output
      const info = this.parseDISMOutput(stdout);

      return info;
    } catch (error) {
      logger.error('Failed to get image info:', error);
      throw error;
    }
  }

  private parseDISMOutput(output: string): any {
    // Simple parser for DISM output
    const lines = output.split('\n');
    const info: any = {};

    for (const line of lines) {
      if (line.includes(':')) {
        const [key, value] = line.split(':').map(s => s.trim());
        info[key] = value;
      }
    }

    return info;
  }
}

export const contentManager = new ContentManager();
```

### 3. Driver Manager Service (backend/src/services/DriverManager.ts)

```typescript
import axios from 'axios';
import { exec } from 'child_process';
import { promisify } from 'util';
import path from 'path';
import fs from 'fs-extra';
import { logger } from '../utils/logger';
import xml2js from 'xml2js';

const execAsync = promisify(exec);

interface DriverPackRequest {
  manufacturer: 'Dell' | 'HP' | 'Lenovo' | 'Microsoft';
  model: string;
  osVersion: string;
}

export class DriverManager {
  private workspacePath = process.env.DRIVER_WORKSPACE || 'C:\\OSD_Workspace\\Drivers';
  private cacheDir = path.join(this.workspacePath, 'cache');

  constructor() {
    fs.ensureDirSync(this.cacheDir);
  }

  /**
   * Get driver pack for specified hardware
   */
  async getDriverPack(request: DriverPackRequest): Promise<string> {
    const cacheKey = `${request.manufacturer}_${request.model}_${request.osVersion}`.replace(/\s/g, '_');
    const cachePath = path.join(this.cacheDir, cacheKey);

    // Check cache
    if (await fs.pathExists(cachePath)) {
      logger.info(`Using cached driver pack: ${cacheKey}`);
      return cachePath;
    }

    // Download based on manufacturer
    let driverPath: string;

    switch (request.manufacturer) {
      case 'Dell':
        driverPath = await this.getDellDriverPack(request.model, request.osVersion);
        break;
      case 'HP':
        driverPath = await this.getHPDriverPack(request.model, request.osVersion);
        break;
      case 'Lenovo':
        driverPath = await this.getLenovoDriverPack(request.model, request.osVersion);
        break;
      case 'Microsoft':
        driverPath = await this.getMicrosoftDriverPack(request.model, request.osVersion);
        break;
      default:
        throw new Error(`Unsupported manufacturer: ${request.manufacturer}`);
    }

    // Cache the driver pack
    await fs.copy(driverPath, cachePath);

    return driverPath;
  }

  /**
   * Download Dell driver pack
   */
  private async getDellDriverPack(model: string, osVersion: string): Promise<string> {
    const catalogURL = 'https://downloads.dell.com/catalog/DriverPackCatalog.cab';
    const catalogPath = path.join(this.cacheDir, 'DellCatalog.cab');
    const catalogXMLPath = path.join(this.cacheDir, 'DriverPackCatalog.xml');

    // Download catalog
    logger.info('Downloading Dell driver catalog...');
    await this.downloadFile(catalogURL, catalogPath);

    // Extract CAB
    await execAsync(`expand "${catalogPath}" "${catalogXMLPath}"`);

    // Parse XML
    const xmlContent = await fs.readFile(catalogXMLPath, 'utf-8');
    const parser = new xml2js.Parser();
    const catalog = await parser.parseStringPromise(xmlContent);

    // Find matching driver pack
    const driverPacks = catalog.DriverPackManifest.DriverPackage;
    const matchingPack = driverPacks.find((pack: any) => {
      const packModel = pack.SupportedSystems[0].Brand[0].Model[0].$.name;
      const packOS = pack.SupportedOperatingSystems[0].OperatingSystem[0].$.osCode;

      return packModel.includes(model) && packOS.includes(osVersion);
    });

    if (!matchingPack) {
      throw new Error(`No driver pack found for Dell ${model} ${osVersion}`);
    }

    const downloadURL = matchingPack.$.path;
    const fileName = path.basename(downloadURL);
    const downloadPath = path.join(this.workspacePath, 'Dell', fileName);

    // Download driver pack
    logger.info(`Downloading Dell driver pack: ${fileName}`);
    await this.downloadFile(downloadURL, downloadPath);

    // Extract if CAB
    if (fileName.endsWith('.cab')) {
      const extractPath = downloadPath.replace('.cab', '');
      await execAsync(`expand "${downloadPath}" -F:* "${extractPath}"`);
      return extractPath;
    }

    return downloadPath;
  }

  /**
   * Download HP driver pack
   */
  private async getHPDriverPack(model: string, osVersion: string): Promise<string> {
    const hpiaAPI = 'https://hpia.hpcloud.hp.com/ref/platformlist.cab';
    const catalogPath = path.join(this.cacheDir, 'HPPlatformList.cab');

    // Download platform list
    logger.info('Downloading HP platform list...');
    await this.downloadFile(hpiaAPI, catalogPath);

    // Extract and parse
    const extractPath = catalogPath.replace('.cab', '.xml');
    await execAsync(`expand "${catalogPath}" "${extractPath}"`);

    const xmlContent = await fs.readFile(extractPath, 'utf-8');
    const parser = new xml2js.Parser();
    const platforms = await parser.parseStringPromise(xmlContent);

    // Find matching platform
    const platform = platforms.ImagePal.Platform.find((p: any) =>
      p.ProductName[0].includes(model)
    );

    if (!platform) {
      throw new Error(`No platform found for HP ${model}`);
    }

    const platformId = platform.SystemID[0];

    // Get SoftPaqs for platform
    const softpaqURL = `https://hpia.hpcloud.hp.com/downloads/${platformId}.cab`;
    const softpaqPath = path.join(this.workspacePath, 'HP', `${platformId}_drivers.cab`);

    logger.info(`Downloading HP driver pack for platform ${platformId}...`);
    await this.downloadFile(softpaqURL, softpaqPath);

    return softpaqPath;
  }

  /**
   * Download Lenovo driver pack
   */
  private async getLenovoDriverPack(model: string, osVersion: string): Promise<string> {
    const catalogURL = 'https://download.lenovo.com/cdrt/td/catalogv2.xml';
    const catalogPath = path.join(this.cacheDir, 'LenovoCatalog.xml');

    // Download catalog
    logger.info('Downloading Lenovo driver catalog...');
    await this.downloadFile(catalogURL, catalogPath);

    // Parse XML
    const xmlContent = await fs.readFile(catalogPath, 'utf-8');
    const parser = new xml2js.Parser();
    const catalog = await parser.parseStringPromise(xmlContent);

    // Find matching driver pack
    const packages = catalog.Products.Product;
    const matchingPackage = packages.find((pkg: any) => {
      const pkgModel = pkg.Queries[0].Types[0].Type[0].$.model;
      const pkgOS = pkg.Queries[0].Types[0].Type[0].$.os;

      return pkgModel.includes(model) && pkgOS.includes(osVersion);
    });

    if (!matchingPackage) {
      throw new Error(`No driver pack found for Lenovo ${model} ${osVersion}`);
    }

    const downloadURL = matchingPackage.Files[0].File[0].$.url;
    const fileName = path.basename(downloadURL);
    const downloadPath = path.join(this.workspacePath, 'Lenovo', fileName);

    // Download driver pack
    logger.info(`Downloading Lenovo driver pack: ${fileName}`);
    await this.downloadFile(downloadURL, downloadPath);

    // Extract if EXE (self-extracting)
    if (fileName.endsWith('.exe')) {
      const extractPath = downloadPath.replace('.exe', '');
      await execAsync(`"${downloadPath}" /VERYSILENT /DIR="${extractPath}" /EXTRACT="YES"`);
      return extractPath;
    }

    return downloadPath;
  }

  /**
   * Download Microsoft Surface driver pack
   */
  private async getMicrosoftDriverPack(model: string, osVersion: string): Promise<string> {
    // Microsoft Surface driver packs are available on their website
    // This is a simplified example
    const surfaceDriverURL = `https://www.microsoft.com/download/drivers/${model.replace(/\s/g, '')}_${osVersion}.msi`;
    const fileName = path.basename(surfaceDriverURL);
    const downloadPath = path.join(this.workspacePath, 'Microsoft', fileName);

    logger.info(`Downloading Microsoft Surface driver pack: ${fileName}`);
    await this.downloadFile(surfaceDriverURL, downloadPath);

    // Extract MSI
    const extractPath = downloadPath.replace('.msi', '');
    await execAsync(`msiexec /a "${downloadPath}" /qn TARGETDIR="${extractPath}"`);

    return extractPath;
  }

  /**
   * Download file helper
   */
  private async downloadFile(url: string, destination: string): Promise<void> {
    fs.ensureDirSync(path.dirname(destination));

    const writer = fs.createWriteStream(destination);

    const response = await axios({
      url,
      method: 'GET',
      responseType: 'stream',
      maxRedirects: 5
    });

    response.data.pipe(writer);

    return new Promise((resolve, reject) => {
      writer.on('finish', resolve);
      writer.on('error', reject);
    });
  }

  /**
   * Auto-detect hardware and get drivers
   */
  async detectAndGetDrivers(): Promise<string[]> {
    // Get hardware info using WMI
    const manufacturer = await this.getWMIProperty('Win32_ComputerSystem', 'Manufacturer');
    const model = await this.getWMIProperty('Win32_ComputerSystem', 'Model');
    const osVersion = await this.getWMIProperty('Win32_OperatingSystem', 'Caption');

    logger.info(`Detected hardware: ${manufacturer} ${model}`);
    logger.info(`OS Version: ${osVersion}`);

    // Get driver pack
    const driverPack = await this.getDriverPack({
      manufacturer: this.normalizeManufacturer(manufacturer),
      model,
      osVersion: this.normalizeOSVersion(osVersion)
    });

    return [driverPack];
  }

  private async getWMIProperty(className: string, property: string): Promise<string> {
    const command = `powershell.exe -Command "(Get-WmiObject ${className}).${property}"`;
    const { stdout } = await execAsync(command);
    return stdout.trim();
  }

  private normalizeManufacturer(manufacturer: string): 'Dell' | 'HP' | 'Lenovo' | 'Microsoft' {
    const lower = manufacturer.toLowerCase();

    if (lower.includes('dell')) return 'Dell';
    if (lower.includes('hp') || lower.includes('hewlett')) return 'HP';
    if (lower.includes('lenovo')) return 'Lenovo';
    if (lower.includes('microsoft')) return 'Microsoft';

    throw new Error(`Unsupported manufacturer: ${manufacturer}`);
  }

  private normalizeOSVersion(osVersion: string): string {
    if (osVersion.includes('Windows 11')) return 'Win11';
    if (osVersion.includes('Windows 10')) return 'Win10';
    return 'Win11';
  }
}

export const driverManager = new DriverManager();
```

### 4. PE ISO Builder Service (backend/src/services/PEBuilder.ts)

```typescript
import { exec } from 'child_process';
import { promisify } from 'util';
import path from 'path';
import fs from 'fs-extra';
import { logger } from '../utils/logger';

const execAsync = promisify(exec);

interface PEBuildConfig {
  name: string;
  peVersion: 'Win10' | 'Win11';
  architecture: 'amd64' | 'x86' | 'arm64';
  drivers?: string[];
  customScripts?: Array<{ name: string; content: string }>;
  serverURL?: string;
  apiKey?: string;
}

export class PEBuilder {
  private adkPath = process.env.ADK_PATH || 'C:\\Program Files (x86)\\Windows Kits\\10';
  private workspacePath = process.env.PE_WORKSPACE || 'C:\\WinPE_Workspace';

  constructor() {
    fs.ensureDirSync(this.workspacePath);
  }

  /**
   * Build custom WinPE ISO
   */
  async buildPE(config: PEBuildConfig): Promise<string> {
    const buildId = Date.now().toString();
    const buildPath = path.join(this.workspacePath, buildId);

    try {
      logger.info(`Starting PE build: ${config.name}`);

      // Step 1: Create base PE
      await this.createBasePE(buildPath, config.architecture);

      // Step 2: Mount WIM
      const mountPath = path.join(buildPath, 'mount');
      await this.mountWIM(path.join(buildPath, 'media', 'sources', 'boot.wim'), mountPath);

      // Step 3: Add packages
      await this.addPEPackages(mountPath);

      // Step 4: Inject drivers
      if (config.drivers) {
        await this.injectDrivers(mountPath, config.drivers);
      }

      // Step 5: Copy deployment agent
      await this.copyDeploymentAgent(mountPath, config);

      // Step 6: Configure startnet.cmd
      await this.configureStartnet(mountPath, config);

      // Step 7: Unmount and save
      await this.unmountWIM(mountPath);

      // Step 8: Create ISO
      const isoPath = await this.createISO(buildPath, buildId);

      logger.info(`PE build completed: ${isoPath}`);

      return isoPath;
    } catch (error) {
      logger.error('PE build failed:', error);
      throw error;
    }
  }

  /**
   * Create base WinPE environment
   */
  private async createBasePE(buildPath: string, arch: string): Promise<void> {
    const copypeCmd = path.join(this.adkPath, 'Assessment and Deployment Kit', 'Windows Preinstallation Environment', `copype.cmd`);

    const command = `"${copypeCmd}" ${arch} "${buildPath}"`;

    logger.info('Creating base PE...');
    const { stdout, stderr } = await execAsync(command);

    if (stderr && !stderr.includes('successfully')) {
      throw new Error(`copype failed: ${stderr}`);
    }

    logger.info('Base PE created');
  }

  /**
   * Mount WIM for editing
   */
  private async mountWIM(wimPath: string, mountPath: string): Promise<void> {
    fs.ensureDirSync(mountPath);

    const command = `dism /Mount-Image /ImageFile:"${wimPath}" /Index:1 /MountDir:"${mountPath}"`;

    logger.info('Mounting WIM...');
    await execAsync(command);
    logger.info('WIM mounted');
  }

  /**
   * Add optional PE packages
   */
  private async addPEPackages(mountPath: string): Promise<void> {
    const packages = [
      'WinPE-WMI',
      'WinPE-NetFx',
      'WinPE-Scripting',
      'WinPE-PowerShell',
      'WinPE-StorageWMI',
      'WinPE-DismCmdlets',
      'WinPE-SecureStartup',
      'WinPE-EnhancedStorage'
    ];

    const packagesPath = path.join(this.adkPath, 'Assessment and Deployment Kit', 'Windows Preinstallation Environment', 'amd64', 'WinPE_OCs');

    for (const pkg of packages) {
      const cabPath = path.join(packagesPath, `${pkg}.cab`);

      if (await fs.pathExists(cabPath)) {
        logger.info(`Adding package: ${pkg}`);

        const command = `dism /Image:"${mountPath}" /Add-Package /PackagePath:"${cabPath}"`;
        await execAsync(command);

        // Add language pack if exists
        const langCabPath = path.join(packagesPath, 'en-us', `${pkg}_en-us.cab`);
        if (await fs.pathExists(langCabPath)) {
          await execAsync(`dism /Image:"${mountPath}" /Add-Package /PackagePath:"${langCabPath}"`);
        }
      }
    }

    logger.info('PE packages added');
  }

  /**
   * Inject drivers into PE
   */
  private async injectDrivers(mountPath: string, driverPaths: string[]): Promise<void> {
    for (const driverPath of driverPaths) {
      logger.info(`Injecting drivers from: ${driverPath}`);

      const command = `dism /Image:"${mountPath}" /Add-Driver /Driver:"${driverPath}" /Recurse /ForceUnsigned`;

      try {
        await execAsync(command);
      } catch (error) {
        logger.warn(`Some drivers failed to inject from ${driverPath}`);
      }
    }

    logger.info('Drivers injected');
  }

  /**
   * Copy deployment agent files
   */
  private async copyDeploymentAgent(mountPath: string, config: PEBuildConfig): Promise<void> {
    const agentSourcePath = path.join(__dirname, '..', '..', '..', 'pe-agent');
    const agentDestPath = path.join(mountPath, 'Windows', 'System32', 'OSDAgent');

    logger.info('Copying deployment agent...');
    await fs.copy(agentSourcePath, agentDestPath);

    // Create config file
    const agentConfig = {
      serverURL: config.serverURL || process.env.SERVER_URL,
      apiKey: config.apiKey || process.env.API_KEY
    };

    await fs.writeJSON(path.join(agentDestPath, 'config.json'), agentConfig);

    // Copy custom scripts
    if (config.customScripts) {
      const scriptsPath = path.join(agentDestPath, 'scripts');
      fs.ensureDirSync(scriptsPath);

      for (const script of config.customScripts) {
        await fs.writeFile(path.join(scriptsPath, script.name), script.content);
      }
    }

    logger.info('Deployment agent copied');
  }

  /**
   * Configure startnet.cmd to launch agent
   */
  private async configureStartnet(mountPath: string, config: PEBuildConfig): Promise<void> {
    const startnetPath = path.join(mountPath, 'Windows', 'System32', 'startnet.cmd');

    const startnetContent = `
@echo off
echo Starting Web-Based OSD...
wpeinit
powershell.exe -ExecutionPolicy Bypass -NoProfile -File X:\\Windows\\System32\\OSDAgent\\Start-OSD.ps1
`.trim();

    await fs.writeFile(startnetPath, startnetContent);
    logger.info('startnet.cmd configured');
  }

  /**
   * Unmount WIM and commit changes
   */
  private async unmountWIM(mountPath: string): Promise<void> {
    const command = `dism /Unmount-Image /MountDir:"${mountPath}" /Commit`;

    logger.info('Unmounting WIM...');
    await execAsync(command, { timeout: 600000 }); // 10 minute timeout
    logger.info('WIM unmounted');
  }

  /**
   * Create bootable ISO
   */
  private async createISO(buildPath: string, buildId: string): Promise<string> {
    const isoPath = path.join(this.workspacePath, `PE_${buildId}.iso`);
    const mediaPath = path.join(buildPath, 'media');

    const makeWinPEMediaCmd = path.join(this.adkPath, 'Assessment and Deployment Kit', 'Windows Preinstallation Environment', 'MakeWinPEMedia.cmd');

    const command = `"${makeWinPEMediaCmd}" /ISO "${mediaPath}" "${isoPath}"`;

    logger.info('Creating ISO...');
    await execAsync(command, { timeout: 600000 });
    logger.info('ISO created');

    return isoPath;
  }

  /**
   * Cleanup build artifacts
   */
  async cleanup(buildPath: string): Promise<void> {
    try {
      await fs.remove(buildPath);
      logger.info(`Cleaned up build path: ${buildPath}`);
    } catch (error) {
      logger.warn(`Failed to cleanup ${buildPath}:`, error);
    }
  }
}

export const peBuilder = new PEBuilder();
```

---

## PE Agent Implementation

### PowerShell Deployment Agent (pe-agent/Start-OSD.ps1)

```powershell
#Requires -Version 7.0

<#
.SYNOPSIS
    Web-Based OSD Deployment Agent
.DESCRIPTION
    Runs in WinPE and launches web-based deployment interface
#>

[CmdletBinding()]
param()

# Configuration
$ConfigPath = "$PSScriptRoot\config.json"
if (Test-Path $ConfigPath) {
    $Config = Get-Content $ConfigPath | ConvertFrom-Json
    $ServerURL = $Config.serverURL
    $APIKey = $Config.apiKey
} else {
    Write-Host "Configuration file not found. Using defaults..." -ForegroundColor Yellow
    $ServerURL = "https://osdserver.company.com"
    $APIKey = "demo-api-key"
}

# Start logging
Start-Transcript -Path "X:\Windows\Temp\OSD-$(Get-Date -Format 'yyyyMMdd-HHmmss').log"

Write-Host "========================================" -ForegroundColor Cyan
Write-Host "  Web-Based OSD Deployment Agent v1.0" -ForegroundColor Cyan
Write-Host "========================================" -ForegroundColor Cyan
Write-Host ""

# Initialize network
Write-Host "[1/5] Initializing network..." -ForegroundColor Yellow
wpeinit
Start-Sleep -Seconds 10

# Test connectivity
Write-Host "[2/5] Testing server connectivity..." -ForegroundColor Yellow
$maxRetries = 5
$retryCount = 0
$connected = $false

while (-not $connected -and $retryCount -lt $maxRetries) {
    try {
        $serverHost = ([System.Uri]$ServerURL).Host
        $ping = Test-Connection -ComputerName $serverHost -Count 2 -Quiet
        if ($ping) {
            $connected = $true
            Write-Host "  ✓ Server is reachable" -ForegroundColor Green
        }
    } catch {
        $retryCount++
        Write-Host "  ✗ Connection attempt $retryCount failed. Retrying..." -ForegroundColor Red
        Start-Sleep -Seconds 5
    }
}

if (-not $connected) {
    Write-Host "  ✗ Cannot reach OSD server. Please check network configuration." -ForegroundColor Red
    Read-Host "Press Enter to exit"
    exit 1
}

# Gather hardware information
Write-Host "[3/5] Gathering hardware information..." -ForegroundColor Yellow
$HardwareInfo = @{
    SerialNumber = (Get-WmiObject Win32_BIOS).SerialNumber
    Manufacturer = (Get-WmiObject Win32_ComputerSystem).Manufacturer
    Model = (Get-WmiObject Win32_ComputerSystem).Model
    UUID = (Get-WmiObject Win32_ComputerSystemProduct).UUID
    TotalMemory = [math]::Round((Get-WmiObject Win32_PhysicalMemory | Measure-Object -Property Capacity -Sum).Sum / 1GB, 2)
    ProcessorName = (Get-WmiObject Win32_Processor).Name
    MACAddress = (Get-NetAdapter | Where-Object Status -eq 'Up' | Select-Object -First 1).MacAddress
    IPAddress = (Get-NetIPAddress -AddressFamily IPv4 | Where-Object {$_.InterfaceAlias -notlike "*Loopback*"} | Select-Object -First 1).IPAddress
}

Write-Host "  Hardware Details:" -ForegroundColor Gray
Write-Host "    Manufacturer: $($HardwareInfo.Manufacturer)" -ForegroundColor Gray
Write-Host "    Model: $($HardwareInfo.Model)" -ForegroundColor Gray
Write-Host "    Serial: $($HardwareInfo.SerialNumber)" -ForegroundColor Gray
Write-Host "    Memory: $($HardwareInfo.TotalMemory) GB" -ForegroundColor Gray

# Register with server
Write-Host "[4/5] Registering with OSD server..." -ForegroundColor Yellow
$headers = @{
    "Authorization" = "Bearer $APIKey"
    "Content-Type" = "application/json"
}

try {
    $response = Invoke-RestMethod -Uri "$ServerURL/api/v1/devices/register" -Method Post -Headers $headers -Body ($HardwareInfo | ConvertTo-Json) -TimeoutSec 30
    $DeviceID = $response.deviceId
    Write-Host "  ✓ Device registered: $DeviceID" -ForegroundColor Green
} catch {
    Write-Host "  ✗ Registration failed: $_" -ForegroundColor Red
    Read-Host "Press Enter to exit"
    exit 1
}

# Launch web UI
Write-Host "[5/5] Launching deployment interface..." -ForegroundColor Yellow
Write-Host ""

$deploymentURL = "$ServerURL/deploy?deviceId=$DeviceID&apiKey=$APIKey"

# Try to launch embedded browser (if available)
$edgeWebView = "X:\Windows\System32\OSDAgent\EdgeWebView\OSDWebView.exe"
if (Test-Path $edgeWebView) {
    Write-Host "  Starting embedded browser..." -ForegroundColor Cyan
    Start-Process $edgeWebView -ArgumentList "--url=$deploymentURL" -Wait
} else {
    # Fallback: Launch PowerShell GUI
    Write-Host "  Starting PowerShell GUI..." -ForegroundColor Cyan
    & "$PSScriptRoot\Show-DeploymentUI.ps1" -DeviceID $DeviceID -ServerURL $ServerURL -APIKey $APIKey
}

Write-Host ""
Write-Host "Deployment complete!" -ForegroundColor Green
Stop-Transcript
```

---

This quick start guide provides the foundational code to build a web-based OSD solution. The next steps would be to:

1. Implement the remaining API endpoints
2. Build the frontend React/Vue application
3. Create the deployment execution engine
4. Test with actual hardware
5. Add security hardening
6. Deploy to production

Would you like me to continue with additional implementation details for any specific component?
