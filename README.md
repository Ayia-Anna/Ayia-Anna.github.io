# AyionphosGI — WebGPU Real-Time GI & Reflections Showcase

Interactive HTML5 WebGPU demo of **AyionphosGI** (Godot 4.8 Forward+ WebGPU) showcasing real-time multi-bounce diffuse global illumination, HDR emissive indirect lighting, and glossy/mirror reflections with zero default ambient/sky fill.

## Live Pages

- **GI Enabled**: `https://ayia-anna.github.io/gi-on/`
- **GI Disabled**: `https://ayia-anna.github.io/gi-off/`

Toggling AyionphosGI in the top-left HUD dynamically syncs the URL path between `/gi-on/` and `/gi-off/`. Direct visits or page refreshes on either path boot straight into that state.

## Controls

- **Button / `G`**: Toggle AyionphosGI ON / OFF
- **Backend button**: Switch between **Tier 2 Semi-Baked Bricks** and **Tier 1 Live**
- **Moving Orb button**: Toggle dynamic emissive emerald orb
- **`1`–`4` buttons / keys**: Switch camera showcase viewpoints
- **Drag mouse + `WASD` / `Q` / `E`**: Free camera look & movement

## Requirements

- A WebGPU-capable browser (Chrome / Edge 113+ or Firefox with WebGPU enabled)
