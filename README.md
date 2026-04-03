# mi-juego-rocketconst floorGeometry = new THREE.PlaneGeometry(20, 40);
const floorMaterial = new THREE.MeshStandardMaterial({ color: 0x228b22 }); // Color verde césped
const floor = new THREE.Mesh(floorGeometry, floorMaterial);
floor.rotation.x = -Math.PI / 2; // Rotarlo para que quede horizontal
scene.add(floor);
// El Auto
const carGroup = new THREE.Group();
const body = new THREE.Mesh(
    new THREE.BoxGeometry(1, 0.5, 2),
    new THREE.MeshStandardMaterial({ color: 0x3366ff })
);
carGroup.add(body);
carGroup.position.y = 0.25; // Subirlo para que no atraviese el suelo
scene.add(carGroup);

// La Pelota
const ball = new THREE.Mesh(
    new THREE.SphereGeometry(0.5, 32, 32),
    new THREE.MeshStandardMaterial({ color: 0xffffff })
);
ball.position.set(0, 0.5, -5);
scene.add(ball);
camera.position.set(0, 5, 10);
camera.lookAt(carGroup.position);

function animate() {
    requestAnimationFrame(animate);
    
    // Aquí puedes añadir movimiento más adelante
    // carGroup.rotation.y += 0.01; 

    renderer.render(scene, camera);
}
animate();
const keys = { w: false, s: false, a: false, d: false };

window.addEventListener('keydown', (e) => {
    if (keys.hasOwnProperty(e.key.toLowerCase())) keys[e.key.toLowerCase()] = true;
});

window.addEventListener('keyup', (e) => {
    if (keys.hasOwnProperty(e.key.toLowerCase())) keys[e.key.toLowerCase()] = false;
});
function animate() {
    requestAnimationFrame(animate);

    // Lógica de movimiento
    if (keys.w) carGroup.translateZ(-0.1); // Avanzar
    if (keys.s) carGroup.translateZ(0.1);  // Retroceder
    if (keys.a) carGroup.rotation.y += 0.03; // Girar izquierda
    if (keys.d) carGroup.rotation.y -= 0.03; // Girar derecha

    // Hacer que la cámara siga al auto (opcional pero recomendado)
    camera.position.x = carGroup.position.x;
    camera.position.z = carGroup.position.z + 10;
    camera.lookAt(carGroup.position);

    renderer.render(scene, camera);
}
