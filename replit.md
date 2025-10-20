# ClipCraft - AI Video Highlight Creator

## Overview

ClipCraft is an AI-powered video editing application that transforms long-form videos into short, viral-ready clips. The platform features **dual-mode editing**:
1. **AI Highlights Mode** - Automatically detects key moments (scene changes, audio peaks, action sequences, speech)
2. **Manual Trimmer Mode** - Precise control to create custom clips with exact start/end times

Users can upload videos (up to 500MB), review AI-detected highlights or manually create clips, preview them in a professional video player with timeline controls, and export optimized short videos using FFmpeg processing. Perfect for content creators who want both automation and precision control.

**Latest Features** (October 2025):
- **Professional Video Editing Suite** with 8 core features:
  - Crop: Aspect ratio presets (16:9, 9:16, 1:1, 4:5, 4:3) + custom rectangles
  - Rotate: 90°, 180°, 270° rotation
  - Flip: Horizontal and vertical flipping
  - Speed: 0.25x to 4x with smart audio processing
  - Loop: Repeat clips 1-10 times
  - Text Overlays: Custom text with position, size, and color
  - Effects: Brightness, contrast, saturation, blur, grayscale, sepia, hue, vignette
  - Trim: Precise start/end time control (existing)
- **Clip Editor** with video preview and tabbed interface (Transform, Timing, Text, Effects)
- Professional video player with play/pause, volume, fullscreen, and timeline scrubber
- Visual highlight ranges displayed on timeline (purple for selected, gray for unselected, pink for manual)
- Manual video trimmer with unlimited custom clips
- Real-time duration calculation and clip management
- FFmpeg-based video processing with comprehensive filter chains (crop → rotate → flip → speed → text → effects)

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Tooling**
- **React 18** with TypeScript for component-based UI development
- **Vite** as the build tool and dev server for fast hot module replacement
- **Wouter** for client-side routing (lightweight alternative to React Router)
- **TanStack Query** for server state management, caching, and data fetching

**UI Component System**
- **shadcn/ui** components built on Radix UI primitives
- **Tailwind CSS** for styling with custom design tokens
- **Class Variance Authority (CVA)** for type-safe component variants
- Design system follows modern video editing tool aesthetics (CapCut, Veed.io inspiration)
- Dark mode primary theme with carefully calibrated color palette for video editing

**State Management Pattern**
- Server state handled by TanStack Query with optimistic updates
- Local component state via React hooks
- No global state management library (relies on React Query cache)

**Key User Flows**
1. Landing page → Upload video (file or URL)
2. Video processing → AI highlight detection (2 seconds)
3. Editor interface with dual modes:
   - **AI Mode**: Select from 4 AI-detected highlights with confidence scores + Edit button for professional editing
   - **Manual Mode**: Add custom clips with precise start/end times (seconds)
4. **Clip Editing Flow** (NEW):
   - Click "Edit" on any highlight → Opens ClipEditor sidebar
   - Video preview shows in editor panel for real-time feedback
   - Adjust crop, rotation, flip, speed, loop, text, and effects
   - Changes saved immediately via PATCH API with toast notifications
5. Video player → Preview full video with highlighted ranges on timeline
6. Export → FFmpeg processes selected clips with all transformations → Download MP4 short video

### Backend Architecture

**Server Framework**
- **Express.js** on Node.js for RESTful API endpoints
- **Middleware pattern** for logging, error handling, and request processing
- Custom Vite integration for SSR-ready dev environment

**File Upload Strategy** (Updated October 2025)
- **Replit App Storage** (Google Cloud Storage) for production-ready cloud file storage
- **Uppy.js** with direct-to-cloud uploads using presigned URLs
- 500MB file size limit for video uploads
- Allowed formats: MP4, MOV, AVI
- All videos stored in cloud storage for autoscale deployment compatibility
- No persistent local filesystem storage required

**Data Storage**
- **In-memory storage** via `MemStorage` class (development/prototype pattern)
- Database-ready interface defined in `IStorage` contract
- Drizzle ORM configured for PostgreSQL migration path
- Schema supports:
  - Users (authentication ready)
  - Videos (source tracking, processing status)
  - Highlights (AI-detected moments with confidence scores)
  - Projects (highlight compilations for export)

**AI Highlight Detection**
- Currently mock implementation generating simulated highlights
- Returns highlights with: start/end times, confidence scores, types (scene_change, audio_peak, action, speech_detection)
- Designed for future integration with actual video analysis services

**API Design Pattern**  (Updated October 2025)
- RESTful endpoints following resource-based URL structure
- POST `/api/videos/upload-url` - Get presigned upload URL from App Storage
- POST `/api/videos/save` - Save video metadata after cloud upload
- GET `/api/videos/:id` - Fetch video metadata
- GET `/api/videos/:id/file` - Stream video file from App Storage with ACL policies
- GET `/api/videos/:id/highlights` - Retrieve AI-detected highlights
- POST `/api/highlights` - Create manual highlight/clip
- PATCH `/api/highlights/:id` - Update highlight properties (crop, speed, effects, etc.)
- POST `/api/projects` - Create highlight compilation (AI or manual clips)
- POST `/api/projects/:id/export` - Download from cloud → FFmpeg process → Upload back to cloud
- GET `/api/projects/:id/download` - Stream export from App Storage

### External Dependencies

**Database**
- **Neon PostgreSQL** via `@neondatabase/serverless` driver
- Connection configured through `DATABASE_URL` environment variable
- Drizzle ORM for schema management and type-safe queries
- Migration system (`drizzle-kit`) for schema versioning

**UI Component Libraries**
- **Radix UI** - Accessible, unstyled component primitives (26+ components including Dialog, Dropdown, Slider, Tabs, Toast)
- **Lucide React** - Icon system
- **React Icons** - Social platform icons (TikTok, Instagram, YouTube)

**Form Handling**
- **React Hook Form** with `@hookform/resolvers` for validation
- **Zod** schema validation with `drizzle-zod` integration

**Cloud Storage Integration** (Implemented October 2025)
- **Replit App Storage** - Google Cloud Storage backend via `@google-cloud/storage`
- **ObjectUploader** component - Uppy.js Dashboard with presigned URL uploads
- **ACL Policies** - Public visibility for all uploaded videos
- **Streaming** - Range request support for video playback
- **Export Pipeline** - Downloads source → FFmpeg processing → Uploads result
- **Autoscale Ready** - No persistent local filesystem dependencies

**Planned Integrations** (not yet implemented)
- Video processing API for actual AI analysis (currently mock highlights)
- Social media platform APIs for direct sharing (TikTok, Instagram, YouTube)
- Video transcoding service for multiple format exports

**Development Tools**
- **Replit plugins** for runtime error overlay, cartographer, dev banner
- **TSX** for TypeScript execution in development
- **ESBuild** for production server bundling