# Hero animation regression checks

Avoid replacing an existing `transform` in entrance keyframes. In `HeroSection.astro`, the slide controls rely on Tailwind's `-translate-x-1/2` for centering. Animating `transform: translateY(...)` would temporarily override that centering. Use the independent `translate` property for the rise and keep button hover effects on the links.

After changing hero motion, run `npm run build` and check the production preview.

1. Open a fresh tab at desktop and phone widths. Check horizontal centering **during** the entrance as well as after it settles. Verify that focusing a link early makes it visible immediately.
2. Reload in the same tab. The entrance and automatic slide changes should stay off. Check the arrows, dots and both links.
3. Start a fresh session with reduced motion enabled, then disable it while the page is open. The content should remain visible without replaying the entrance.
