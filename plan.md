# Migration Plan: Deduplicate and Optimize for Vercel Express Deployment

## Current State Analysis

### Issues
1. **Code Duplication**: Two separate API implementations
   - `/backend/server.js` - Express server with full REST API
   - `/api/*` - Vercel serverless functions duplicating the same logic
   
2. **Configuration Duplication**:
   - `/backend/.env` - Backend-specific environment variables
   - `/.env.local` - Root-level environment variables
   - `/vercel.json` - Manual Vercel configuration (not needed for Express auto-detection)

3. **Package Management**:
   - `package.json` only exists in `/backend/` folder
   - No root-level package.json
   - **node_modules in multiple locations** (root and backend)
   - **No .gitignore** - node_modules not properly ignored

4. **Git Hygiene**:
   - Missing `.gitignore` file
   - `node_modules/` directories not ignored
   - Environment files may not be properly ignored

### Current Architecture
```
mealplanner/
├── api/                    # Serverless functions (DUPLICATE)
│   ├── search.js
│   └── favourites/
│       ├── index.js
│       └── [id].js
├── backend/                # Express server (PRIMARY)
│   ├── package.json
│   ├── server.js
│   └── .env
├── frontend/               # Static frontend
├── lib/
│   └── mongoose.js
├── .env.local             # Root env (DUPLICATE)
└── vercel.json            # Manual config (NOT NEEDED)
```

## Migration Plan

### Phase 1: Restructure Project Layout
**Goal**: Move Express server to root level for Vercel auto-detection

1. **Create .gitignore first** (if doesn't exist):
   - Create proper `.gitignore` before moving files
   - Prevents accidentally committing node_modules during restructure

2. **Move backend files to root**:
   - Move `/backend/server.js` → `/index.js` (or `/server.js`)
   - Move `/backend/package.json` → `/package.json`
   - Update `package.json` main field to point to the new location

3. **Update file references**:
   - Update require paths in the moved server file (e.g., `../lib/mongoose` → `./lib/mongoose`)

4. **Clean up node_modules**:
   - Delete `/backend/node_modules/` directory (will reinstall at root)
   - Delete `/backend/package-lock.json`
   - Keep root `node_modules/` temporarily (will be regenerated)

### Phase 2: Consolidate Environment Variables & Git Configuration
**Goal**: Single source of truth for environment configuration and proper git hygiene

1. **Merge environment files**:
   - Combine `/backend/.env` and `/.env.local` into a single `/.env`
   - Review all variables and eliminate duplicates
   - Document required variables in README

2. **Create/Update .gitignore**:
   - Create `.gitignore` if it doesn't exist
   - Ensure `.env` and `.env.local` are ignored
   - Add `node_modules/` to ignore (currently both root and backend have node_modules)
   - Add other common ignores:
     ```
     # Dependencies
     node_modules/
     package-lock.json
     
     # Environment variables
     .env
     .env.local
     .env.*.local
     
     # Build outputs
     dist/
     build/
     
     # Logs
     *.log
     npm-debug.log*
     
     # OS files
     .DS_Store
     
     # IDE
     .vscode/
     .idea/
     
     # Vercel
     .vercel
     ```

3. **Clean up existing node_modules**:
   - Remove `/backend/node_modules` after moving package.json to root
   - Keep only root-level `node_modules` after restructure
   - Run `npm install` in root after moving package.json

4. **Add .env.example template**:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/mealplanner
   RECIPE_API_ID=your_edamam_app_id
   RECIPE_API_KEY=your_edamam_api_key
   RECIPE_API_BASE_URL=https://api.edamam.com/api/recipes/v2
   PORT=3000
   NODE_ENV=development
   ```

3. **Environment variables needed**:
   ```
   MONGODB_URI=...
   RECIPE_API_ID=...
   RECIPE_API_KEY=...
   RECIPE_API_BASE_URL=https://api.edamam.com/api/recipes/v2
   PORT=3000
   NODE_ENV=production
   ```

### Phase 3: Remove Duplicate API Code
**Goal**: Single Express implementation

1. **Delete serverless function files**:
   - Remove `/api/search.js`
   - Remove `/api/favourites/index.js`
   - Remove `/api/favourites/[id].js`
   - Remove `/api/` directory entirely

2. **Verify Express routes cover all functionality**:
   - ✅ GET `/api/search` - recipe search with ingredients & diet filters
   - ✅ GET `/api/favourites` - fetch all favourites
   - ✅ POST `/api/favourites` - add favourite
   - ✅ DELETE `/api/favourites/:id` - remove favourite

### Phase 4: Simplify Vercel Configuration
**Goal**: Let Vercel auto-detect Express app

1. **Remove `/vercel.json`**:
   - Delete the file entirely
   - Vercel will automatically detect Express and deploy as serverless functions

2. **Add minimal Vercel configuration (if needed)**:
   - Only if we need to customize build settings
   - Example minimal config:
   ```json
   {
     "buildCommand": "npm install",
     "devCommand": "npm start"
   }
   ```

### Phase 5: Update Frontend Configuration
**Goal**: Ensure frontend works with new backend structure

1. **Update API endpoint URLs in frontend**:
   - Check `/frontend/script.js` for hardcoded URLs
   - Ensure it uses relative paths `/api/*` or environment-based URLs

2. **Static file serving**:
   - Verify Express serves frontend files correctly (if needed)
   - Or keep frontend separate and let Vercel handle static files

### Phase 6: Update Package.json Scripts
**Goal**: Consistent development and deployment commands

```json
{
  "name": "mealplanner",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "node backend/test-mongo.js"
  },
  "dependencies": {
    "axios": "^1.7.2",
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "mongoose": "^8.5.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

### Phase 7: Testing & Validation
**Goal**: Ensure everything works locally and on Vercel

1. **Local testing**:
   - Run `npm install` in root (clean install)
   - Verify no duplicate `node_modules` directories exist
   - Run `npm start` and test all endpoints
   - Verify frontend can communicate with backend
   - Test MongoDB connection
   - Test Edamam API integration

2. **Git verification**:
   - Run `git status` and verify `node_modules/` is not listed
   - Verify `.env` files are not listed
   - Check that only necessary files are tracked
   - Commit changes with descriptive message

3. **Vercel deployment testing**:
   - Deploy to Vercel preview environment
   - Set environment variables in Vercel dashboard
   - Test all API endpoints
   - Verify serverless function behavior
   - Check logs for any errors

4. **Edge cases to test**:
   - Missing environment variables (graceful degradation)
   - CORS for production domain
   - Database connection failures
   - API rate limiting

## Final Structure

```
mealplanner/
├── index.js               # Express server (moved from backend/)
├── package.json           # Moved from backend/
├── package-lock.json      # Generated by npm install
├── node_modules/          # Single node_modules at root (gitignored)
├── .env                   # Single env file (merged, gitignored)
├── .env.example           # Template for developers
├── .gitignore             # Proper git configuration
├── lib/
│   └── mongoose.js        # Shared DB connection
├── frontend/              # Static frontend files
│   ├── index.html
│   ├── script.js
│   └── styles.css
└── README.md              # Updated documentation
```

## Benefits

1. **Simplified Architecture**: Single Express implementation instead of duplicate serverless functions
2. **Better Development Experience**: Same code runs locally and on Vercel
3. **Reduced Maintenance**: No need to keep two implementations in sync
4. **Automatic Scaling**: Vercel automatically converts Express routes to serverless functions
5. **Cost Efficiency**: Better resource utilization with Vercel's Express optimization
6. **Cleaner Codebase**: Eliminated ~150 lines of duplicate code

## Vercel Express Integration

Vercel automatically:
- Detects Express applications
- Converts each route into an optimized serverless function
- Handles cold starts efficiently
- Provides automatic HTTPS and CDN
- Scales based on traffic

No manual configuration needed if following Express best practices!

## Rollback Plan

If issues arise:
1. Keep `/api/` folder in git history (don't force push)
2. Restore `vercel.json` from git
3. Revert package.json and server.js moves
4. Redeploy previous version on Vercel

## Next Steps

1. Create feature branch: `git checkout -b refactor/deduplicate-express`
2. Execute Phase 1-7 systematically
3. Test thoroughly locally
4. Deploy to Vercel preview
5. Merge to main after validation
