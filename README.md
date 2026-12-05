# Twinfit

Scan your body with your phone, get a 3D model of you, and see how clothes will fit your real shape, not a picture of them on someone else.

**Built so far:** body measurements from an iPhone scan (no tape measure), and a fit check that compares any piece of clothing with clothes you already own that fit well.

**Next:** a map of where a garment will be tight or loose on your 3D body, then real cloth draped on it.

![Measuring a test body: the scan with its measuring lines on the left, the distance around the body at every height on the right](images/test-body-chart.png)

*Above: a made-up test body with known sizes. The tool gets chest, waist, hips and neck exactly right.*

## How it works

1. **Scan.** The iPhone's depth sensor (LiDAR) makes a 3D scan of a person standing still.
2. **Cut out the person.** If the scan caught the whole room, the code finds the body and drops everything else.
3. **Slice.** The body is cut into thin level slices from feet to head.
4. **Measure.** The code reads the distance around each slice, the way a tape measure would, and picks out chest, waist, hips, neck, thigh, inseam and shoulder width.
5. **Fix messy scans.** Real scans have hair on top of the head, clothes bridging the legs and arms touching the sides. The code fits a standard 3D body model (SMPL-X) to the scan and measures that instead. It can also reshape the model to match real tape measurements, to check its accuracy.
6. **See it.** A small 3D viewer lets you spin the scan and the fitted body side by side.

## Fit check

You measure a few clothes that fit you well, laid flat. For any new piece, Twinfit tells you how it differs, for example "2.5 in tighter in the thigh and 1 in longer than your favourite jeans", and how much room it leaves on your scanned body.

## Built with

Python · iPhone LiDAR (Scaniverse) · trimesh · SMPL-X · PyTorch · matplotlib

## Code

The code is private. I'm happy to walk through it or share access with recruiters on request. You can reach me through my [GitHub profile](https://github.com/ezueb).

---

© 2026 D'Adrean Calderon. All rights reserved. No part of this project may be copied or reused without written permission.
