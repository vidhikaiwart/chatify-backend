# Vercel Deployment Notes

## Socket.io Limitation
Vercel serverless functions don't support WebSocket connections (Socket.io). 

### Options:
1. **Deploy backend on a different platform** that supports WebSockets:
   - Railway
   - Render
   - Heroku
   - DigitalOcean App Platform
   - AWS EC2/ECS

2. **Use Vercel with external WebSocket service**:
   - Ably
   - Pusher
   - Socket.io with Redis adapter on separate server

3. **Remove real-time features** for Vercel deployment (messages will work but without live updates)

## Current Configuration
The server.js has been updated to work on Vercel without Socket.io. Real-time features are disabled.

## Environment Variables Required on Vercel
- MONGO_URI
- JWT_SECRET
- NODE_ENV
- CLIENT_URL
- RESEND_API_KEY
- EMAIL_FROM
- EMAIL_FROM_NAME
- CLOUDINARY_CLOUD_NAME
- CLOUDINARY_API_KEY
- CLOUDINARY_API_SECRET
- ARCJET_KEY
- ARCJET_ENV
