# Bit&Beam User Guide

This guide provides step-by-step instructions for using the Bit&Beam document management system.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Logging In](#logging-in)
3. [Dashboard Overview](#dashboard-overview)
4. [Document Upload](#document-upload)
5. [Document Classification](#document-classification)
6. [Searching Documents](#searching-documents)
7. [Building Management](#building-management)
8. [User Profile and Settings](#user-profile-and-settings)

## Getting Started

### System Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection
- User account provided by your administrator

### Accessing the System

The Bit&Beam system can be accessed at:
- Production: [http://amos.b-iq.net](http://amos.b-iq.net)
- Development: [http://localhost:8080](http://localhost:8080) (for local instances)

Upon accessing the system, you'll be presented with the welcome screen:

![Welcome Page](../Images/welcomepage.png)

## Logging In

1. From the welcome screen, click the **Login** button
2. Enter your email address and password
3. Click **Login** to access the system

![Login Page](../Images/loginpage.png)

If you've forgotten your password, please contact your system administrator.

## Dashboard Overview

After successful login, you'll be directed to the homepage dashboard:

![Home Page](../Images/homepage.png)

The dashboard provides:

1. **Sidebar Navigation** - Access to buildings, document categories, and settings
2. **Document Overview** - Recently accessed documents and statistics
3. **Quick Actions** - Common tasks like uploading new documents
4. **Notifications** - System alerts and document processing updates

### Sidebar Navigation

The sidebar allows you to:
- Browse documents by building
- Access categorized documents
- View recent uploads
- Configure settings

## Document Upload

Bit&Beam supports uploading various document formats including PDFs, images, and office documents.

### Upload Steps

1. Click the **Upload** button in the dashboard or sidebar
2. Drag and drop files into the upload area or click to browse for files
3. Wait for the initial processing (the system will show a progress indicator)

![Home Page with AI Analysis](../Images/homepageaianalysis.png)

*The system performs AI analysis and OCR processing during upload*

![Home Page Loading](../Images/homepageloading.png)

*Upload progress is displayed in real-time*

## Document Classification

After upload, the system will automatically attempt to classify your document:

![Document Metadata Popup](../Images/documentpopup2.png)

1. **Review the suggested classification** - The AI will suggest a document category
2. **Confirm or change the category** - Select the appropriate document type
3. **Associate with a building** - Choose the relevant building if applicable
4. **Click Save** to confirm

### Category-Specific Metadata

When changing the document category, the system automatically triggers additional metadata extraction specific to that document type:

![Document Category Popup](../Images/documentpopuocategory.png)

For example:
- Energy certificates will extract energy efficiency values
- Building permits will extract approval dates
- Floor plans will identify dimensions

This feature allows for highly specialized metadata without requiring manual entry.

## Searching Documents

The search functionality allows you to find documents using:

1. **Natural language queries** - Type questions or descriptions
2. **Filters** - Narrow results by building, category, date, and more
3. **Full-text search** - Search within document content

### Advanced Search Tips

- Use quotes for exact phrases: "energy certificate"
- Filter by date: "documents from January 2025"
- Combine filters: "floor plans for Building A created last month"

## Building Management

Buildings serve as the primary organizational structure:

1. Navigate to the **Buildings** section in the sidebar
2. Select a building to view associated documents
3. Use the building filter when searching to limit results

## User Profile and Settings

### Profile Management

1. Click your username in the top-right corner
2. Select **Profile** to view and edit your information
3. Update your display name, contact information, and notification preferences

### Theme Settings

Bit&Beam supports both light and dark modes:

1. Click the **Theme** toggle in the sidebar footer
2. Select your preferred appearance
3. Your choice will be remembered across sessions

## Getting Help

For additional assistance:

- Use the AI Assistant button in the bottom-right corner for contextual help
- Contact your system administrator for account issues
- Email support@bitandbeam.com for technical problems
