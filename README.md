Monaco F1 - CDN template

Instructions:
1. Clone or download this repo.
2. Run `npm install` then `npm run dev`.
3. Open the local URL or import the GitHub repo into CodeSandbox: https://codesandbox.io/s/github/YOUR_USERNAME/monaco-f1-cdn

Notes:
- This build references CDN-hosted HDRI and a public glTF sample model. If the glTF URL is unavailable, the app uses a procedural placeholder car.
- To swap in a better Ferrari glTF, replace `modelUrl` in src/scene/Car.jsx with a reliable .gltf/.glb link.
