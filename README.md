# Power-strawflower
While thinking about this code, I forgot my swimming goggles.

![buh](https://github.com/nicolasbaez/Power-strawflower/blob/main/xp067.gif)
```javascript
setup = (_) => createCanvas((w = 500), w);
k = 0;
draw = (_) => {
  h = 255;
  noFill();
  background(0, 16);
  for (i = 0; i <= w; i += w / 16) {
    for (j = 0; j <= w; j += w / 16) {
      a = createVector(i, j);
      b = createVector(sin(i + k * 1.5) * 16, cos(j + k * 0.7) * 8);
      a.add(b);
      stroke(0, h, h, noise(i, j, k) * h);
      circle(a.x, a.y, 8);
    }
  }
  if (k == 0) saveGif("xp067.gif", 430, { delay: 0, units: "frames" });
  k += noise(k) * 0.1;
};
