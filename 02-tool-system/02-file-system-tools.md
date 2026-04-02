# File System Tools

## Introduction

Claude Code implements a comprehensive suite of file system tools that provide safe, controlled access to file operations. These tools enable AI agents to read, write, and manipulate files while maintaining security boundaries and providing detailed feedback.

## FileEditTool - Precision File Editing

### Core Architecture
```typescript
// FileEditTool implementation for precise string replacement
export class FileEditTool implements Tool<FileEditInput, FileEditResult> {
  name = 'file_edit';
  description = 'Edit files by replacing exact string matches';
  
  inputSchema = {
    type: 'object',
    properties: {
      file_path: {
        type: 'string',
        description: 'Absolute path to the file to edit'
      },
      old_string: {
        type: 'string',
        description: 'Exact string to replace'
      },
      new_string: {
        type: 'string',
        description: 'New string to insert'
      },
      explanation: {
        type: 'string',
        description: 'Explanation of the edit being made'
      }
    },
    required: ['file_path', 'old_string', 'new_string']
  };
  
  async execute(input: FileEditInput, context: ToolUseContext): Promise<FileEditResult> {
    // 1. Validate file path and permissions
    await this.validateFileAccess(input.file_path, context);
    
    // 2. Read current file content
    const currentContent = await this.readFileContent(input.file_path);
    
    // 3. Perform precise string replacement
    const editResult = await this.performEdit(currentContent, input);
    
    // 4. Validate edit result
    await this.validateEditResult(editResult, input);
    
    // 5. Write updated content
    await this.writeFileContent(input.file_path, editResult.newContent);
    
    // 6. Track edit for history
    await this.trackFileEdit(input, editResult, context);
    
    return {
      success: true,
      file_path: input.file_path,
      changes_made: editResult.changesMade,
      explanation: input.explanation
    };
  }
}
```

### Edit Validation and Safety
```typescript
// Comprehensive edit validation
class EditValidator {
  async validateEditOperation(
    content: string,
    oldString: string,
    newString: string
  ): Promise<EditValidation> {
    const validation: EditValidation = {
      isValid: true,
      warnings: [],
      errors: []
    };
    
    // Check if old string exists
    if (!content.includes(oldString)) {
      validation.errors.push('Old string not found in file content');
      validation.isValid = false;
      return validation;
    }
    
    // Check for multiple matches
    const occurrences = this.countOccurrences(content, oldString);
    if (occurrences > 1) {
      validation.warnings.push(`Old string appears ${occurrences} times - all will be replaced`);
    }
    
    // Check for syntax changes (if applicable)
    if (this.isCodeFile(content)) {
      const syntaxValidation = await this.validateSyntaxChange(content, oldString, newString);
      validation.warnings.push(...syntaxValidation.warnings);
      validation.errors.push(...syntaxValidation.errors);
    }
    
    // Check for dangerous patterns
    const dangerousPatterns = this.detectDangerousPatterns(newString);
    validation.warnings.push(...dangerousPatterns);
    
    return validation;
  }
  
  private detectDangerousPatterns(content: string): string[] {
    const warnings: string[] = [];
    
    // Check for potential security issues
    if (content.includes('eval(') || content.includes('exec(')) {
      warnings.push('Edit contains potentially dangerous eval/exec calls');
    }
    
    // Check for file system operations
    if (content.includes('rm -rf') || content.includes('sudo rm')) {
      warnings.push('Edit contains dangerous file system operations');
    }
    
    // Check for network operations
    if (content.includes('curl') || content.includes('wget')) {
      warnings.push('Edit contains network operations');
    }
    
    return warnings;
  }
}
```

### Multi-Edit Operations
```typescript
// Batch file editing capabilities
export class MultiEditTool implements Tool<MultiEditInput, MultiEditResult> {
  name = 'multi_edit';
  description = 'Perform multiple edits on a single file';
  
  async execute(input: MultiEditInput, context: ToolUseContext): Promise<MultiEditResult> {
    const results: EditResult[] = [];
    
    // Read file once
    const originalContent = await this.readFileContent(input.file_path);
    let currentContent = originalContent;
    
    // Apply edits sequentially
    for (const edit of input.edits) {
      const editResult = await this.applyEdit(currentContent, edit);
      currentContent = editResult.newContent;
      results.push(editResult);
    }
    
    // Write final content
    await this.writeFileContent(input.file_path, currentContent);
    
    // Track multi-edit operation
    await this.trackMultiEdit(input, results, context);
    
    return {
      success: true,
      file_path: input.file_path,
      edits_applied: results.length,
      edit_results: results
    };
  }
}
```

## FileReadTool - Safe File Reading

### Core Reading Capabilities
```typescript
// FileReadTool with advanced features
export class FileReadTool implements Tool<FileReadInput, FileReadResult> {
  name = 'file_read';
  description = 'Read file contents with optional offset and limit';
  
  inputSchema = {
    type: 'object',
    properties: {
      file_path: {
        type: 'string',
        description: 'Absolute path to the file to read'
      },
      offset: {
        type: 'number',
        description: 'Line number to start reading from (1-based)'
      },
      limit: {
        type: 'number',
        description: 'Maximum number of lines to read'
      },
      encoding: {
        type: 'string',
        description: 'File encoding (default: utf-8)',
        default: 'utf-8'
      }
    },
    required: ['file_path']
  };
  
  async execute(input: FileReadInput, context: ToolUseContext): Promise<FileReadResult> {
    // 1. Validate file access
    await this.validateFileAccess(input.file_path, context);
    
    // 2. Check file existence and type
    const fileStats = await this.getFileStats(input.file_path);
    
    // 3. Handle different file types
    if (this.isImageFile(input.file_path)) {
      return await this.readImageFile(input.file_path, fileStats);
    }
    
    if (this.isBinaryFile(input.file_path)) {
      return await this.readBinaryFile(input.file_path, fileStats);
    }
    
    // 4. Read text file
    return await this.readTextFile(input, fileStats);
  }
  
  private async readTextFile(input: FileReadInput, stats: FileStats): Promise<FileReadResult> {
    const content = await fs.readFile(input.file_path, { encoding: input.encoding || 'utf-8' });
    const lines = content.split('\n');
    
    // Apply offset and limit
    const startLine = input.offset ? Math.max(1, input.offset) - 1 : 0;
    const endLine = input.limit ? startLine + input.limit : lines.length;
    const selectedLines = lines.slice(startLine, endLine);
    
    return {
      success: true,
      file_path: input.file_path,
      content: selectedLines.join('\n'),
      line_count: selectedLines.length,
      total_lines: lines.length,
      encoding: input.encoding || 'utf-8',
      file_size: stats.size,
      last_modified: stats.mtime
    };
  }
}
```

### Image File Handling
```typescript
// Advanced image file processing
class ImageFileReader {
  async readImageFile(filePath: string): Promise<ImageFileResult> {
    try {
      // Read image metadata
      const metadata = await this.getImageMetadata(filePath);
      
      // Generate preview if needed
      const preview = await this.generateImagePreview(filePath);
      
      return {
        success: true,
        file_path: filePath,
        file_type: 'image',
        format: metadata.format,
        dimensions: metadata.dimensions,
        file_size: metadata.fileSize,
        preview: preview,
        metadata: metadata
      };
      
    } catch (error) {
      return {
        success: false,
        file_path: filePath,
        error: `Failed to read image: ${error.message}`
      };
    }
  }
  
  private async getImageMetadata(filePath: string): Promise<ImageMetadata> {
    const imageBuffer = await fs.readFile(filePath);
    const metadata = await sharp(imageBuffer).metadata();
    
    return {
      format: metadata.format,
      dimensions: {
        width: metadata.width || 0,
        height: metadata.height || 0
      },
      fileSize: imageBuffer.length,
      colorSpace: metadata.space,
      hasAlpha: metadata.hasAlpha || false
    };
  }
  
  private async generateImagePreview(filePath: string): Promise<string> {
    // Generate base64 preview for terminal display
    const imageBuffer = await fs.readFile(filePath);
    const resizedBuffer = await sharp(imageBuffer)
      .resize({ width: 80, height: 20, fit: 'inside' })
      .png()
      .toBuffer();
    
    return `data:image/png;base64,${resizedBuffer.toString('base64')}`;
  }
}
```

## FileWriteTool - Controlled File Writing

### Safe File Writing
```typescript
// FileWriteTool with safety checks
export class FileWriteTool implements Tool<FileWriteInput, FileWriteResult> {
  name = 'file_write';
  description = 'Write content to files with safety checks';
  
  inputSchema = {
    type: 'object',
    properties: {
      file_path: {
        type: 'string',
        description: 'Absolute path to the file to write'
      },
      content: {
        type: 'string',
        description: 'Content to write to the file'
      },
      create_directories: {
        type: 'boolean',
        description: 'Create parent directories if they do not exist',
        default: false
      },
      backup: {
        type: 'boolean',
        description: 'Create backup of existing file',
        default: true
      },
      encoding: {
        type: 'string',
        description: 'File encoding (default: utf-8)',
        default: 'utf-8'
      }
    },
    required: ['file_path', 'content']
  };
  
  async execute(input: FileWriteInput, context: ToolUseContext): Promise<FileWriteResult> {
    // 1. Validate file path and permissions
    await this.validateFileWrite(input.file_path, context);
    
    // 2. Create directories if requested
    if (input.create_directories) {
      await this.createParentDirectories(input.file_path);
    }
    
    // 3. Create backup if file exists and backup requested
    let backupPath: string | undefined;
    if (input.backup && await this.fileExists(input.file_path)) {
      backupPath = await this.createBackup(input.file_path);
    }
    
    // 4. Validate content
    await this.validateContent(input.content, input);
    
    // 5. Write file
    await this.writeFileContent(input.file_path, input.content, input.encoding);
    
    // 6. Track write operation
    await this.trackFileWrite(input, backupPath, context);
    
    return {
      success: true,
      file_path: input.file_path,
      bytes_written: Buffer.byteLength(input.content, input.encoding || 'utf-8'),
      backup_path: backupPath,
      encoding: input.encoding || 'utf-8'
    };
  }
  
  private async validateContent(content: string, input: FileWriteInput): Promise<void> {
    // Check for dangerous content
    const dangerousPatterns = [
      /rm\s+-rf\s+\//,  // Dangerous rm commands
      /sudo\s+rm/,      // Sudo rm commands
      /eval\s*\(/,      // eval() calls
      /exec\s*\(/,      // exec() calls
      /system\s*\(/     // system() calls
    ];
    
    for (const pattern of dangerousPatterns) {
      if (pattern.test(content)) {
        throw new Error(`Content contains potentially dangerous pattern: ${pattern}`);
      }
    }
    
    // Check file size limits
    const maxSize = getMaxFileSize();
    if (content.length > maxSize) {
      throw new Error(`Content exceeds maximum file size: ${content.length} > ${maxSize}`);
    }
  }
}
```

### Backup and Recovery
```typescript
// File backup and recovery system
class FileBackupManager {
  async createBackup(filePath: string): Promise<string> {
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    const backupPath = `${filePath}.backup.${timestamp}`;
    
    try {
      await fs.copyFile(filePath, backupPath);
      return backupPath;
    } catch (error) {
      throw new Error(`Failed to create backup: ${error.message}`);
    }
  }
  
  async restoreFromBackup(backupPath: string, originalPath: string): Promise<void> {
    if (!await this.fileExists(backupPath)) {
      throw new Error(`Backup file not found: ${backupPath}`);
    }
    
    try {
      await fs.copyFile(backupPath, originalPath);
    } catch (error) {
      throw new Error(`Failed to restore from backup: ${error.message}`);
    }
  }
  
  async listBackups(filePath: string): Promise<BackupInfo[]> {
    const dir = path.dirname(filePath);
    const baseName = path.basename(filePath);
    const backupPattern = new RegExp(`${baseName}.backup.(\\d{4}-\\d{2}-\\d{2}T\\d{2}-\\d{2}-\\d{2}-\\d{3}Z)`);
    
    const files = await fs.readdir(dir);
    const backups: BackupInfo[] = [];
    
    for (const file of files) {
      const match = file.match(backupPattern);
      if (match) {
        const backupPath = path.join(dir, file);
        const stats = await fs.stat(backupPath);
        
        backups.push({
          path: backupPath,
          timestamp: new Date(match[1]),
          size: stats.size
        });
      }
    }
    
    return backups.sort((a, b) => b.timestamp.getTime() - a.timestamp.getTime());
  }
}
```

## File System Utilities

### GlobTool - Pattern Matching
```typescript
// GlobTool for file pattern matching
export class GlobTool implements Tool<GlobInput, GlobResult> {
  name = 'glob';
  description = 'Find files matching glob patterns';
  
  inputSchema = {
    type: 'object',
    properties: {
      pattern: {
        type: 'string',
        description: 'Glob pattern to match files'
      },
      directory: {
        type: 'string',
        description: 'Directory to search in (default: current directory)'
      },
      max_results: {
        type: 'number',
        description: 'Maximum number of results to return',
        default: 100
      },
      include_hidden: {
        type: 'boolean',
        description: 'Include hidden files in results',
        default: false
      }
    },
    required: ['pattern']
  };
  
  async execute(input: GlobInput, context: ToolUseContext): Promise<GlobResult> {
    const searchDir = input.directory || context.cwd;
    
    // Validate directory access
    await this.validateDirectoryAccess(searchDir, context);
    
    // Perform glob search
    const matches = await this.performGlobSearch(input, searchDir);
    
    // Limit results
    const limitedMatches = matches.slice(0, input.max_results);
    
    // Get file stats
    const fileInfos = await this.getFileInfos(limitedMatches);
    
    return {
      success: true,
      pattern: input.pattern,
      directory: searchDir,
      matches: fileInfos,
      total_matches: matches.length,
      truncated: matches.length > input.max_results
    };
  }
  
  private async performGlobSearch(input: GlobInput, searchDir: string): Promise<string[]> {
    const options: glob.Options = {
      cwd: searchDir,
      dot: input.include_hidden || false,
      absolute: true,
      nodir: false
    };
    
    try {
      return await glob(input.pattern, options);
    } catch (error) {
      throw new Error(`Glob pattern error: ${error.message}`);
    }
  }
  
  private async getFileInfos(filePaths: string[]): Promise<FileInfo[]> {
    const fileInfos: FileInfo[] = [];
    
    for (const filePath of filePaths) {
      try {
        const stats = await fs.stat(filePath);
        fileInfos.push({
          path: filePath,
          type: stats.isDirectory() ? 'directory' : 'file',
          size: stats.size,
          modified: stats.mtime,
          created: stats.birthtime
        });
      } catch (error) {
        // Skip files that can't be accessed
        continue;
      }
    }
    
    return fileInfos;
  }
}
```

### File Operations Validation
```typescript
// Comprehensive file operation validation
class FileOperationValidator {
  async validateFileAccess(filePath: string, context: ToolUseContext): Promise<void> {
    // Check path traversal
    if (this.containsPathTraversal(filePath)) {
      throw new Error('Path traversal detected');
    }
    
    // Check if path is within allowed directories
    if (!this.isPathAllowed(filePath, context)) {
      throw new Error(`Access denied to path: ${filePath}`);
    }
    
    // Check file existence
    if (await this.fileExists(filePath)) {
      const stats = await fs.stat(filePath);
      
      // Check if it's a directory when file operation expected
      if (stats.isDirectory()) {
        throw new Error('Path points to a directory, not a file');
      }
      
      // Check file size limits
      if (stats.size > this.getMaxFileSize()) {
        throw new Error(`File too large: ${stats.size} bytes`);
      }
    }
  }
  
  private containsPathTraversal(filePath: string): boolean {
    const normalized = path.normalize(filePath);
    return normalized.includes('..') || normalized.includes('~');
  }
  
  private isPathAllowed(filePath: string, context: ToolUseContext): boolean {
    const allowedPaths = this.getAllowedPaths(context);
    const resolvedPath = path.resolve(filePath);
    
    return allowedPaths.some(allowedPath => 
      resolvedPath.startsWith(path.resolve(allowedPath))
    );
  }
  
  private getAllowedPaths(context: ToolUseContext): string[] {
    return [
      context.cwd,
      ...context.allowedDirectories || []
    ];
  }
}
```

## Research Implications

### 1. File System Security
- **Path Validation**: Comprehensive path traversal and access control
- **Content Validation**: Dangerous pattern detection in file content
- **Backup System**: Automatic backup creation for safe operations
- **Permission Integration**: Integration with global permission system

### 2. File Type Handling
- **Multi-format Support**: Text, binary, and image file handling
- **Encoding Detection**: Automatic encoding detection and conversion
- **Metadata Extraction**: Rich metadata extraction for different file types
- **Preview Generation**: Terminal-friendly preview generation

### 3. Operation Safety
- **Atomic Operations**: Atomic file operations to prevent corruption
- **Rollback Capabilities**: Backup-based rollback for failed operations
- **Size Limiting**: File size and complexity limits
- **Validation Framework**: Multi-layer validation before operations

---

**File Reference**: `restored-src/src/tools/FileEditTool/`, `restored-src/src/tools/FileReadTool/`, `restored-src/src/tools/FileWriteTool/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `utils/file.js`, `utils/fileHistory.js`, `utils/permissions/`
