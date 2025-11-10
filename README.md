# Local Package Development Setup

This is a monorepo-style local package development setup with two interconnected packages for real-time library development and testing.

## Project Structure

```
my-package-example/
├── my-lib/          # TypeScript React library (@myorg/my-lib)
│   ├── src/
│   │   └── index.ts # Library exports
│   ├── dist/        # Compiled output (generated)
│   └── package.json
├── my-app/          # Vite React application
│   ├── src/
│   │   └── main.tsx # App entry point
│   └── package.json
└── README.md
```

## Quick Start

### 1. Install Dependencies

```bash
# Install library dependencies
cd my-lib
npm install

# Install app dependencies
cd ../my-app
npm install
```

### 2. Link Library for Development

```bash
# Create global link for the library
cd my-lib
npm link

# Link the library in the app
cd ../my-app
npm link @myorg/my-lib
```

### 3. Development Workflow

**Terminal 1 - Library with watch mode:**

```bash
cd my-lib
npm run build -- --watch
```

**Terminal 2 - Application dev server:**

```bash
cd my-app
npm run dev
```

Now edits in your library reflect instantly after rebuild!

### 4. Cleanup (when done testing)

```bash
cd my-app
npm unlink @myorg/my-lib
npm install
```

## Development Commands

### Library (`my-lib/`)

- `npm run build` - Compile TypeScript to `dist/`
- `npm run build -- --watch` - Compile with watch mode for development

### Application (`my-app/`)

- `npm run dev` - Start Vite development server
- `npm run build` - Build for production

## How It Works

1. **Library Development**: The `my-lib` package exports TypeScript functions/components
2. **Local Linking**: `npm link` creates a symlink so the app uses the local library instead of a published version
3. **Real-time Updates**: TypeScript watch mode rebuilds the library automatically, and Vite's HMR picks up the changes
4. **Import Pattern**: The app imports from `@myorg/my-lib` as if it were a published package

## Package Details

### Library (`@myorg/my-lib`)

- **Entry Point**: `src/index.ts`
- **Build Output**: `dist/index.js` + `dist/index.d.ts`
- **Peer Dependencies**: React ^18.0.0
- **Build Tool**: TypeScript compiler (`tsc`)

### Application (`my-app`)

- **Framework**: React + Vite
- **Entry Point**: `src/main.tsx`
- **Development**: Vite dev server with HMR
- **Build Tool**: Vite

## Troubleshooting

### Build Issues

- Ensure TypeScript is installed in `my-lib`: `npm install -D typescript`
- Check that `my-lib/dist/` exists after running `npm run build`

### Linking Issues

- Verify symlink exists: `ls -la my-app/node_modules/@myorg/`
- If link is broken, unlink and relink both packages
- Restart the dev server after linking changes

### Import Errors

- Make sure the library is built before starting the app
- Check that exports in `my-lib/src/index.ts` match your imports
- Verify React versions are compatible between packages

## Example Usage

```tsx
// my-lib/src/index.ts
export const greet = (name: string) => `Hi ${name}, from linked library!`;

// my-app/src/main.tsx
import { greet } from '@myorg/my-lib';
console.log(greet('World')); // "Hi World, from linked library!"
```
