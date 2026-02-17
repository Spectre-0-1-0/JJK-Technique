# 🎮 Quick Reference Guide

## Gesture Controls

| Your Gesture | Technique | What You'll See |
|--------------|-----------|-----------------|
| 👈 **Left index up** | 蒼 BLUE | Cyan particles spiral **INWARD** to center |
| 👉 **Right index up** | 赫 RED | Red particles explode **OUTWARD** from center |
| 👆👆 **Both index up (Close)** | 虚式「茈」PURPLE | Chaotic purple destruction (Merged) |
| 👆👆 **Both index up (Far)** | 蒼 & 赫 DUAL | Blue and Red techniques active simultaneously |
| 🙏 **Prayer hands** | 伏魔御厨子 SHRINE | Dark red architectural temple structure |
| 👐 **Open palms close** | 無量空処 VOID | Cosmic domain with flowing information streams |
| ✊✊ **Both fists** | 魔虚羅 MAHORAGA | Spinning golden wheel above dark figure |
| 🔫🖐 **Right gun + Left open** | ■開■ FUGA | Blazing fire arrow with massive bloom |
| 🤷 **No gesture** | NEUTRAL | Ambient dark blue particle sphere |

## Visual Indicators

### Hand Skeleton Colors
- **Cyan skeleton** = Your LEFT hand
- **Red skeleton** = Your RIGHT hand

### Video Border Colors
- **White** = Neutral
- **Cyan** = Blue active
- **Red** = Red active
- **Purple** = Purple active
- **Bright cyan** = Void active
- **Dark red** = Shrine active
- **Dark purple** = Mahoraga active
- **Red-orange** = Fuga active

### Technique Name Display
Shows at top of screen with Japanese and English names

## Tips for Best Results

### Lighting
- ✅ Good, even lighting on your hands
- ✅ Avoid backlighting
- ✅ Face a light source

### Distance
- ✅ Keep hands 30-60cm from camera
- ✅ Ensure both hands visible when using two-hand gestures
- ✅ Don't move hands too fast

### Gestures
- ✅ Hold gesture steady for 0.5-1 second
- ✅ Make clear, distinct gestures
- ✅ For prayer: palms very close but not touching
- ✅ For open palms close: moderate distance apart

### Performance
- ✅ Close other browser tabs
- ✅ Use Chrome or Edge for best performance
- ✅ Check console (F12) for FPS and errors

## Troubleshooting

### "Camera not working"
- Grant camera permissions when prompted
- Check if another app is using the camera
- Refresh the page

### "Gestures not detected"
- Improve lighting
- Move hands closer to camera
- Make gestures more distinct
- Check console for hand detection logs

### "Low FPS / Laggy"
- Close other applications
- Use a more powerful device
- Check if hardware acceleration is enabled in browser

### "Wrong technique activating"
- Hold gesture more clearly
- Check gesture priority (Purple > Void > Shrine > Mahoraga > Blue > Red > Neutral)
- Ensure only intended hands are making gestures

## Keyboard Shortcuts

- **F12** = Open browser console (see debug logs)
- **F5** = Refresh page
- **F11** = Fullscreen mode

## What to Expect

### Neutral State
- Small dark blue sphere
- Gentle rotation
- Minimal bloom

### Blue (LEFT hand)
- Particles clearly move **toward center**
- Cyan color dominates
- 3 spiral arms visible
- Smooth inward motion

### Red (RIGHT hand)
- Particles clearly move **away from center**
- Red-white color dominates
- 3 explosion arms visible
- Screen shakes slightly

### Purple (BOTH hands)
- Chaotic, unpredictable motion
- Purple color dominates
- Dual spirals (one in, one out)
- Intense screen shake
- Maximum bloom effect

### Infinite Void
- Bright white ring visible
- Vertical streams flowing upward
- Twinkling stars in background
- Peaceful, cosmic feel
- No screen shake

### Malevolent Shrine
- Dark red ground plane
- 4 pillars at corners
- Curved roof structure
- **Static** (no rotation)
- Ominous atmosphere

### Mahoraga
- Golden spinning wheel above
- Dark purple figure in center
- Ground cracks spreading
- Counter-rotating vortex
- Dramatic and ominous

### Fuga (Divine Flame)
- Massive flaming arrow core
- Swirling fire spirals
- Heat distortion shimmering
- Embers trailing behind
- Extreme brightness and shake

## Performance Expectations

- **Good Hardware**: 45-60 FPS
- **Average Hardware**: 30-45 FPS
- **Low-End Hardware**: 20-30 FPS

If FPS drops below 20, consider:
- Closing other apps
- Using a better device
- Reducing browser window size

## Console Commands

Open console (F12) and type:

```javascript
// Check current FPS (approximate)
console.log('Rendering at ~60 FPS');

// Check particle count
console.log(PARTICLE_COUNT); // Should show 20000

// Check current technique
console.log(currentTechnique);

// Check hand gestures
console.log('Left:', leftHandGesture, 'Right:', rightHandGesture);
```

## Fun Experiments

1. **Rapid Switching**: Quickly alternate between Blue and Red
2. **Smooth Transitions**: Watch particles smoothly transition between states
3. **Domain Clash**: Switch between Void and Shrine rapidly
4. **Ultimate Combo**: Blue → Red → Purple sequence
5. **Summoning Sequence**: Neutral → Shrine → Mahoraga

## Easter Eggs

- Watch the Purple technique's event horizon ring rotate
- Notice the Void's information streams flow upward
- See the Mahoraga wheel tilt as it spins
- Observe the Shrine's perfect architectural symmetry
- Feel the screen shake intensity difference between Red and Purple

---

**Enjoy controlling the Limitless Technique!** 🎊
