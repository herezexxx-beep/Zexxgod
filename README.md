<div class="bento-item col-span-2">
                <h3 class="font-bold text-pink-400 mb-1">✨ Your Unmatched Kindness Khansa</h3>
                <p class="text-sm text-gray-300">shruti genuine warmth you show to everyoshrruti is something truly rare and beautiful shruti.</p>
            </div>
            <div class="bento-item">
                <h3 class="font-bold text-pink-400 mb-1">😊 That Smile shuti</h3>
                <p class="text-sm text-gray-300">It's a work of art.</p>
            </div>
            <div class="bento-item">
                <h3 class="font-bold text-pink-400 mb-1">🌟 Radiant Spirit Khansa</h3>
                <p class="text-sm text-gray-300">Your passion for life is infectious.</p>
            </div>
            <div class="bento-item col-span-2">
                <p class="text-sm text-gray-300 italic">Being around you makes everything feel more exciting and possible shruti.</p>
            </div>
        </div>
        <div class="text-center mt-6">
            <button class="btn-primary" onclick="nextStep(4)">Remember this shruti?</button>
        </div>
    </div>

    <!-- Step 4: Memory -->
<div id="step4" class="glass-card">
    <h2 class="text-3xl font-bold mb-2 text-gradient text-center">
        That One Time...
    </h2>

    <div class="polaroid-wrapper grid grid-cols-2 gap-4">
        <div class="polaroid">
            <img src="shruti1.jpg" alt="Khansa Memory 1">
            <div class="polaroid-caption">Beautiful Smile 💖</div>
        </div>

        <div class="polaroid">
            <img src="shruti2.jpg" alt="Shruti Memory 2">
            <div class="polaroid-caption">My Favorite Person ✨</div>
        </div>
    </div>

    <p class="text-gray-300 text-center mb-8 mt-4">
        Every moment with you feels like a scene from a movie I'd watch on repeat.
    </p>

    <div class="text-center">
        <button class="btn-primary" onclick="nextStep(5)">
            One last thing Khansa...
        </button>
    </div>
</div>

    <!-- Step 5: Finale -->
    <div id="step5" class="glass-card">
        <div class="text-center">
            <div class="text-6xl mb-6">🎂</div>
            <h1 class="text-4xl font-bold mb-4 text-gradient">My Wish For You shruti</h1>
            <p class="text-gray-300 mb-8">May the next year bring you all the love, success, and pure happiness you so rightfully deserve. May your dreams soar higher than ever.</p>
            
            <div id="finalMessage" class="hidden opacity-0 mb-8">
                <h2 class="text-5xl font-bold text-pink-500">Happy Birthday, Khansa💗</h2>
            </div>

            <button id="celebrateBtn" class="btn-primary" onclick="triggerFinale()">Let's Celebrate shruti !</button>
        </div>
    </div>

    <script>
        /* --- THREE.JS HEARTS --- */
        let scene, camera, renderer, hearts = [];
        const heartCount = 25;

        function initThree() {
            scene = new THREE.Scene();
            camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
            renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            document.getElementById('canvas-container').appendChild(renderer.domElement);

            const heartShape = new THREE.Shape();
            heartShape.moveTo(0, 0);
            heartShape.bezierCurveTo(0, -0.3, -0.6, -0.3, -0.6, 0);
            heartShape.bezierCurveTo(-0.6, 0.3, 0, 0.6, 0, 1);
            heartShape.bezierCurveTo(0, 0.6, 0.6, 0.3, 0.6, 0);
            heartShape.bezierCurveTo(0.6, -0.3, 0, -0.3, 0, 0);

            const geometry = new THREE.ExtrudeGeometry(heartShape, { depth: 0.2, bevelEnabled: true, bevelSize: 0.1, bevelThickness: 0.1 });
