# Deployment Notes

**Frontend**: Vercel - Build: `npm run build`, Output: `dist/`, Env: `VITE_API_URL=https://your-render-backend.onrender.com/api`

**Backend**: Render - Start: `node server.js`, Env: `MONGO_URI` & `PORT=5000`

**Database**: MongoDB Atlas with Mongoose - Connection string in Render environment variables

**Version Control**: GitHub - Auto-deploy on push to `main` branch

**Deployment**: Push to GitHub → Render backend auto-deploys → Vercel frontend auto-deploys

**Pre-Deploy**: Add `.env` vars to Render/Vercel, whitelist IP in MongoDB Atlas, verify CORS settings
