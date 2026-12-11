
let x;
let y;

function setup() {
  createCanvas(400, 400);
  x = random(400);
  y = random(400);
}

function draw() {
  background(220);

  // Movimento aleatório do ponto
  x = x + random(-2, 2);
  y = y + random(-2, 2);

  // Mantém o ponto dentro da tela
  x = constrain(x, 0, 400);
  y = constrain(y, 0, 400);

  // Calcula a distância até o mouse
  let distancia = dist(mouseX, mouseY, x, y);

  // Círculo que acompanha o mouse
  circle(mouseX, mouseY, distancia);

  // Ponto escondido
  // circle(x, y, 10);

  // Verifica se encontrou
  if (distancia < 10) {
    textSize(24);
    text("Encontrei!", 140, 200);
    noLoop();
  }
}
