# 🧠 WebSocket Demo (TypeScript)

A simple WebSocket server built using **TypeScript** and the **ws** library.  
This project demonstrates real-time two-way communication between a server and connected clients. ⚡  

project setup
1. initialize the project
   npm init -y

2 install typescript
  npm install typescript --save-dev

3.initialize typescript configuration
  npx tsc --init

4. update tsconfig.json
 set these two options
"rootDir": "./src",
"outDir": "./dist",

5.Install WebSocket dependencies
  npm install ws
  npm install --save-dev @types/ws


6. folder structure
 websocket-demo/
├── src/
│   └── index.ts
├── dist/
├── package.json
├── tsconfig.json
└── README.md

7.packge.json
  "scripts": {
    "dev": "tsc -b && node ./dist/index.js"
  },





