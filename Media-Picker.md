

The `MediaPicker` component is a comprehensive media attachment manager used in the general complain component. Here's what it does:

### **Core Capabilities:**

1. **Image Handling**
   - **Pick from Gallery**: Select images from photo library (quality: 0.7)
   - **Capture Photo**: Take new photos using device camera
   - Supports description text for each image

2. **Video Handling**
   - **Pick from Library**: Select existing videos from gallery
   - **Record Video**: Capture new videos with camera (max 60 seconds, medium quality for compatibility)
   - Displays videos with native video player controls
   - Full-screen video preview with 16:9 aspect ratio

3. **Audio Recording**
   - **Voice Capture**: Record audio notes using device microphone
   - Real-time recording indicator with stop button
   - Playback functionality for recorded audio
   - Uses high-quality audio recording presets (saves as .m4a files)

4. **Document/File Upload**
   - **Pick Any Document**: Select files of any type using document picker
   - Supports various file formats beyond just media

### **Key Features:**

- **Attachment Limit**: Configurable max attachments (default: 5)
- **Description Field**: Each attachment can have a text description
- **Remove/Delete**: Individual deletion for images, videos, and audio
- **Visual Organization**: 
  - Images/documents shown in a vertical list with thumbnails
  - Voice notes displayed horizontally in a scrollable row
  - Videos shown separately in a dedicated section
- **Permission Handling**: Requests camera and microphone permissions when needed
- **Update Mode Support**: Can load and display existing attachments (with attachmentId)
- **Backend Integration**: Connects to `deleteAttachment` API for removing persisted attachments

