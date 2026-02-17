# JJK: Limitless Technique Visualizer

## 🎯 Current Status: ALL PHASES COMPLETE! 🎉

An interactive web-based particle system that responds to hand gestures using MediaPipe and Three.js, inspired by Jujutsu Kaisen's Gojo Satoru and Sukuna techniques.

## ✅ Implemented Features

### Core Techniques (All Working!)
- **NEUTRAL STATE**: Ambient dark blue particle sphere (5% active particles)
- **蒼 BLUE (Attraction)**: LEFT hand index up → Cyan inward spiraling particles
- **赫 RED (Repulsion)**: RIGHT hand index up → Red-white outward exploding particles
- **虚式「茈」HOLLOW PURPLE**: BOTH hands index up → Chaotic purple destruction
- **無量空処 INFINITE VOID**: Both hands open palms close → Gojo's cosmic domain
- **伏魔御厨子 MALEVOLENT SHRINE**: Both hands prayer → Sukuna's architectural domain
- **八握剣異戒神将魔虚羅 MAHORAGA**: Left fist + right open → Sukuna's ultimate shikigami
- **■開■ FUGA (Divine Flame)**: Both hands finger gun forward → Sukuna's ultimate fire attack

### Technical Features
- ✅ 20,000 particle system with BufferGeometry
- ✅ Real-time hand tracking (both hands independently)
- ✅ Smooth velocity-based transitions
- ✅ Dynamic bloom post-processing
- ✅ Screen shake effects
- ✅ Color-coded hand skeleton overlay
- ✅ Film grain texture
- ✅ Gesture priority system

## 🚀 How to Use

1. **Open the file**: Open `index.html` in Chrome, Edge, or Firefox
2. **Allow camera access**: Grant webcam permissions when prompted
3. **Try the gestures**:
   - **LEFT hand index finger up** → Blue (particles spiral INWARD)
   - **RIGHT hand index finger up** → Red (particles explode OUTWARD)
   - **BOTH hands index fingers up** → Purple (chaotic destruction)
   - **BOTH hands open palms close together** → Infinite Void (cosmic domain)
   - **BOTH hands prayer gesture** → Malevolent Shrine (dark architecture)
   - **BOTH fists** → Mahoraga (dharma wheel summoning)
   - **RIGHT gun + LEFT open** → Fuga (Divine Flame arrow)
   - **No gesture** → Neutral state

## 🎨 Visual Feedback

- **Hand skeleton overlay**: 
  - Left hand = Cyan color
  - Right hand = Red color
- **Technique name display**: Updates in real-time at the top
- **Video border**: Changes color based on active technique
- **Bloom intensity**: Varies per technique (Neutral: 1.0, Blue: 2.5, Red: 2.8)

## 🔧 Technical Details

### Hand Tracking
- **MediaPipe Hands** with `maxNumHands: 2`
- **Mirrored video feed** for intuitive control
- **Gesture detection**: Index up, open palm, fist, prayer
- **Hand identification**: Correctly distinguishes left from right

### Particle System
- **Count**: 20,000 particles
- **Renderer**: WebGL with antialiasing, pixel ratio capped at 2
- **Camera**: FOV 75, position z=55
- **Transitions**: Velocity-based with friction (lerp factor 0.1, friction 0.85)

### Performance
- **Target FPS**: 30+ minimum, 45+ target
- **Optimization**: Float32Array buffers, efficient attribute updates

## 🎉 All Techniques Implemented!

All 7 techniques from the specification are now fully functional:

### ✅ Phase 0-11 Complete
- ✅ Phase 0: Foundation (Three.js + 20K particles)
- ✅ Phase 1: Post-processing (Bloom effects)
- ✅ Phase 2: Hand tracking (MediaPipe)
- ✅ Phase 3: Gesture detection
- ✅ Phase 4: Neutral state
- ✅ Phase 5: Blue technique (Attraction)
- ✅ Phase 6: Red technique (Repulsion)
- ✅ Phase 7: Transition system (Velocity-based)
- ✅ Phase 8: Hollow Purple (Ultimate combination)
- ✅ Phase 9: Infinite Void (Gojo's domain)
- ✅ Phase 10: Malevolent Shrine (Sukuna's domain)
- ✅ Phase 11: Mahoraga Summoning (Shikigami)
- ✅ Phase 12: Gesture priority system

### Technique Details

**Hollow Purple (虚式「茈」)**
- Chaotic oscillating core
- Dual counter-rotating spirals
- Turbulent random motion
- Event horizon ring
- Maximum bloom (4.0)
- Intense screen shake

**Infinite Void (無量空処)**
- White event horizon ring
- Vertical information streams (8 streams)
- Inner spiral vortex
- Twinkling stars background
- Floating glyphs
- Peaceful cosmic atmosphere

**Malevolent Shrine (伏魔御厨子)**
- Dark red ground plane
- 4 corner pillars
- Curved roof structure
- Ominous background particles
- Static (no rotation)
- Architectural precision

**Mahoraga Summoning (八握剣異戒神将魔虚羅)**
- Spinning 8-spoked dharma wheel (above)
- Dark silhouette forming (center)
- Radial ground cracks (12 cracks)
- Counter-rotating vortex
- Ominous purple aura
- Dramatic entrance


## 🐛 Known Issues

- Gesture detection may need fine-tuning for accuracy (especially prayer gesture)
- Performance may vary on lower-end hardware with all techniques active
- Hand tracking requires good lighting conditions
- Some techniques may need gesture to be held for 0.5-1 second

## 💡 Tips

- **Lighting**: Ensure good lighting for better hand detection
- **Distance**: Keep hands at a moderate distance from camera (30-60cm)
- **Background**: Plain backgrounds work best for hand tracking
- **Gestures**: Hold gestures steady for 0.5-1 second for best results

## 🎮 Controls Summary

| Gesture | Hand | Technique | Effect |
|---------|------|-----------|--------|
| Index finger up | LEFT | Blue | Inward spiral (attraction) |
| Index finger up | RIGHT | Red | Outward explosion (repulsion) |
| Both index up | BOTH | Purple | Chaotic destruction |
| Open palms close | BOTH | Void | Infinite domain |
| Prayer gesture | BOTH | Shrine | Malevolent shrine |
| Both fists | BOTH | Mahoraga | Shikigami summoning |
| Right gun + Left open | BOTH | Fuga | Divine flame arrow |

## 📊 Performance Metrics

Check browser console for:
- ✅ Phase completion confirmations
- ✅ Particle count verification
- ✅ Renderer pixel ratio
- ✅ Camera initialization status
- ✅ Technique change logs
- ✅ Hand gesture detection logs

## 🔍 Debugging

Open browser console (F12) to see:
- Hand gesture states: `Left: index_up, Right: neutral`
- Technique changes: `Technique changed: neutral → blue`
- Any errors or warnings

## 📝 File Structure

```
jjk/
└── index.html (single file - complete application)
```

All CSS, JavaScript, and dependencies are embedded in the single HTML file for easy deployment.

## 🌐 Dependencies (CDN)

- Three.js v0.160.0
- MediaPipe Hands
- MediaPipe Camera Utils
- MediaPipe Drawing Utils

All loaded via CDN - no installation required!

---

**Created**: February 16, 2026  
**Status**: ✅ ALL PHASES COMPLETE - All 7 techniques fully functional!  
**Total Lines of Code**: ~1,400 lines (single HTML file)  
**Techniques**: 7 (Neutral, Blue, Red, Purple, Void, Shrine, Mahoraga)
