<script lang="ts">
    // Deterministic PRNG so the server and client render identical particles
    // and hydration doesn't mismatch.
    function mulberry32(seed: number) {
        return () => {
            seed |= 0;
            seed = (seed + 0x6d2b79f5) | 0;
            let t = Math.imul(seed ^ (seed >>> 15), 1 | seed);
            t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
            return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
        };
    }

    const random = mulberry32(20261206);

    const BALL_COUNT = 42;

    type Ball = {
        id: number;
        left: number;
        size: number;
        duration: number;
        delay: number;
        drift: number;
        alpha: number;
        blur: number;
        far: boolean;
    };

    const balls: Ball[] = Array.from({ length: BALL_COUNT }, (_, i) => {
        const far = random() > 0.55;

        return {
            id: i,
            left: random() * 100,
            size: far ? 8 + random() * 8 : 3 + random() * 6,
            duration: 9 + random() * 12,
            // Negative delay starts the effect already in motion.
            delay: -(random() * 22),
            drift: (random() - 0.5) * 90,
            alpha: far ? 0.1 + random() * 0.12 : 0.22 + random() * 0.3,
            blur: far ? 1.2 + random() * 1.3 : 0,
            far
        };
    });
</script>

<div class="snowfall" aria-hidden="true">
    {#each balls as ball (ball.id)}
        <span
            class="snowball"
            class:far={ball.far}
            style="
                left: {ball.left}%;
                width: {ball.size}px;
                height: {ball.size}px;
                --alpha: {ball.alpha.toFixed(2)};
                --duration: {ball.duration.toFixed(2)}s;
                --delay: {ball.delay.toFixed(2)}s;
                --drift: {ball.drift.toFixed(1)}px;
                --blur: {ball.blur.toFixed(2)}px;
            "
        ></span>
    {/each}
</div>

<style>
    .snowfall {
        position: fixed;
        inset: 0;
        z-index: 0;
        overflow: hidden;
        pointer-events: none;
    }

    .snowball {
        position: absolute;
        top: -5vh;
        display: block;
        border-radius: 9999px;
        background: radial-gradient(
            circle at 32% 28%,
            rgba(255, 252, 245, 0.95) 0%,
            rgba(226, 217, 203, var(--alpha)) 42%,
            rgba(190, 180, 165, 0) 72%
        );
        filter: blur(var(--blur));
        opacity: calc(var(--alpha) + 0.25);
        box-shadow: 0 0 6px rgba(255, 244, 226, calc(var(--alpha) * 0.45));
        will-change: transform;
        animation: snowball-fall var(--duration) linear var(--delay) infinite;
    }

    /* Farther balls are softer and dimmer for depth. */
    .snowball.far {
        opacity: calc(var(--alpha) + 0.08);
    }

    @keyframes snowball-fall {
        0% {
            transform: translate3d(0, -10vh, 0);
        }
        50% {
            transform: translate3d(var(--drift), 50vh, 0);
        }
        100% {
            transform: translate3d(calc(var(--drift) * -0.4), 110vh, 0);
        }
    }

    @media (max-width: 640px) {
        .snowball.far {
            display: none;
        }
    }

    @media (prefers-reduced-motion: reduce) {
        .snowfall {
            display: none;
        }
    }
</style>
