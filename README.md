# Install Autopsy and Analyze the Disk File and Folder Configuration

## AIM
To install **Autopsy** and use it to analyze the disk’s file and folder configuration for forensic investigation.

## REQUIREMENTS
- **Operating System**: Windows 10/11, macOS, or Linux
- **Tools**:  
  - [Autopsy Digital Forensics Platform](https://www.autopsy.com/)  
  - Optional: Sleuth Kit CLI tools for deeper analysis
- **Test Data**: Disk image file (`.dd`, `.img`, `.E01`)

## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Drive] --> B[Install Autopsy]
    B --> C[Create New Case in Autopsy]
    C --> D[Add Data Source: Disk Image]
    D --> E["Autopsy Modules Run: File System, Metadata, Keywords"]
    E --> F[File & Folder Structure View]
    F --> G[Export / Recover Files]
```
## DESIGN STEPS:
### Step 1:
Download Autopsy from the official website and install it on your system.

### Step 2:
Launch Autopsy and create a new case.

### Step 3:
Add your disk image or physical drive as the data source.

### Step 4:
Allow Autopsy to run its built-in ingest modules (file system analysis, hash lookup, keyword search, metadata extraction).

### Step 5:
View the file and folder hierarchy in the left-hand tree panel.

### Step 6:
Export or recover files if required for the investigation.

## PROGRAM(Windows)

1. Download Autopsy from autopsy.com.
2. Install and launch the application.
3. Select **New Case → Name your case → Choose case folder**.
4. Click Add **Data Source → Select Disk Image → Browse to file**.
5. Choose ingest modules (file system, metadata, hash lookup, keyword search).
6. Wait for processing to finish.
7. Explore file/folder structure in the navigation pane.
8.Export selected files for further examination.

## OUTPUT:
File and Folder Configuration Analysis Results
<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/5ad0e838-dac6-42cd-8b96-1f8e939a4a3d" />

<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/6ecfe59f-1927-4442-8dd0-d6e5308d78d3" />

<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/eddf628e-8b42-487f-a0b4-b3307ee01c42" />

<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/9700de6d-0085-41a9-8c2a-f420bf95a514" />

<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/73cd4c46-35b8-4192-9173-4a577e87def2" />

<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/292ad151-0fa2-4970-a85e-63dd89068fb5" />

<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/73fabce0-5cb4-4d89-b830-0d5d9f3ee676" />

## RESULT:
Autopsy was installed successfully and used to analyze disk, file, and folder configuration for forensic investigation.
