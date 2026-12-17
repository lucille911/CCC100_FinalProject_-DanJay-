// Simple Dash game v2 (Processing)
// SPACE or mouse = jump (hold to keep jumping)
// F = change the cube's face
// Obstacles: spikes, double spikes, and blocks (land on top, don't hit the side!)

float playerX = 100;
float playerY;
float velocityY = 0;
float gravity = 0.8;
float jumpPower = -13;
float groundY = 300;
float playerSize = 40;
float angle = 0;
boolean onGround = true;

float speed = 6;
int score = 0;
int coinCount = 0;
int face = 0;
boolean gameOver = false;
int spawnTimer = 60;

ArrayList<Obstacle> obstacles = new ArrayList<Obstacle>();
ArrayList<Coin> coins = new ArrayList<Coin>();

class Obstacle {
  float x;
  int type;
  float w;

  Obstacle(float x, int type) {
    this.x = x;
    this.type = type;
    if (type == 0) w = 30;
    else if (type == 1) w = 60;
    else w = 40;
  }

  void show() {
    stroke(255);
    strokeWeight(2);
    if (type == 2) {
      fill(40, 120, 255);
      rect(x, groundY - 40, 40, 40);
      noFill();
      rect(x + 8, groundY - 32, 24, 24);
    } else {
      fill(0);
      int count = (type == 1) ? 2 : 1;
      for (int i = 0; i < count; i++) {
        triangle(x + i * 30, groundY, x + i * 30 + 30, groundY, x + i * 30 + 15, groundY - 40);
      }
    }
  }
}

class Coin {
  float x, y;

  Coin(float x, float y) {
    this.x = x;
    this.y = y;
  }

  void show() {
    stroke(180, 130, 0);
    strokeWeight(2);
    fill(255, 215, 0);
    ellipse(x, y, 24, 24);
    noFill();
    ellipse(x, y, 12, 12);
  }
}

void setup() {
  size(600, 400);
  resetGame();
}

void resetGame() {
  playerY = groundY - playerSize;
  velocityY = 0;
  angle = 0;
  speed = 6;
  score = 0;
  coinCount = 0;
  spawnTimer = 60;
  gameOver = false;
  obstacles.clear();
  coins.clear();
}

void draw() {
  background(30, 40, 90);

  noStroke();
  fill(15, 20, 50);
  rect(0, groundY, width, height - groundY);
  stroke(0, 255, 255);
  strokeWeight(3);
  line(0, groundY, width, groundY);

  if (!gameOver) updateGame();

  for (Obstacle o : obstacles) o.show();
  for (Coin c : coins) c.show();
  drawPlayer();

  fill(255);
  textSize(22);
  text("Score: " + score, 20, 32);
  text("Coins: " + coinCount, 20, 58);
  textSize(14);
  text("F = change face", 480, 25);

  if (gameOver) {
    textSize(40);
    text("GAME OVER", 190, 140);
    textSize(20);
    text("Press SPACE or click to restart", 170, 175);
  }
}

void updateGame() {
  if (onGround && ((keyPressed && key == ' ') || mousePressed)) {
    velocityY = jumpPower;
  }

  float prevBottom = playerY + playerSize;
  velocityY += gravity;
  playerY += velocityY;
  onGround = false;

  if (playerY + playerSize >= groundY) {
    playerY = groundY - playerSize;
    velocityY = 0;
    onGround = true;
  }

  if (onGround) angle = round(angle / HALF_PI) * HALF_PI;
  else angle += 0.12;

  for (Obstacle o : obstacles) {
    o.x -= speed;

    boolean overlapX = playerX + playerSize > o.x && playerX < o.x + o.w;
    if (!overlapX) continue;

    if (o.type == 2) {
      float top = groundY - 40;
      if (prevBottom <= top + 1 && playerY + playerSize >= top) {
        playerY = top - playerSize;
        velocityY = 0;
        onGround = true;
      } else if (playerY + playerSize > top) {
        gameOver = true;
      }
    } else {
      boolean hitX = playerX + playerSize > o.x + 8 && playerX < o.x + o.w - 8;
      boolean hitY = playerY + playerSize > groundY - 30;
      if (hitX && hitY) gameOver = true;
    }
  }

  for (int i = coins.size() - 1; i >= 0; i--) {
    Coin c = coins.get(i);
    c.x -= speed;
    float d = dist(playerX + playerSize / 2, playerY + playerSize / 2, c.x, c.y);
    if (d < 30) {
      coinCount++;
      coins.remove(i);
    } else if (c.x < -20) {
      coins.remove(i);
    }
  }

  for (int i = obstacles.size() - 1; i >= 0; i--) {
    if (obstacles.get(i).x < -80) {
      obstacles.remove(i);
      score++;
    }
  }

  spawnTimer--;
  if (spawnTimer <= 0) {
    spawnObstacle();
    spawnTimer = int(random(260, 360) / speed);
  }

  speed = min(speed + 0.003, 10);
}

void spawnObstacle() {
  int type = int(random(3));
  Obstacle o = new Obstacle(width + 20, type);
  obstacles.add(o);

  if (random(1) < 0.7) {
    coins.add(new Coin(o.x + o.w / 2, groundY - 110));
  }
}

void drawPlayer() {
  pushMatrix();
  translate(playerX + playerSize / 2, playerY + playerSize / 2);
  rotate(angle);
  rectMode(CENTER);

  stroke(0);
  strokeWeight(2);
  fill(255, 220, 0);
  rect(0, 0, playerSize, playerSize);

  drawFace();

  rectMode(CORNER);
  popMatrix();
}

void drawFace() {
  fill(0);
  stroke(0);
  strokeWeight(2);

  if (gameOver) {
    line(-13, -11, -5, -3);
    line(-5, -11, -13, -3);
    line(5, -11, 13, -3);
    line(13, -11, 5, -3);
    noFill();
    arc(0, 13, 16, 10, PI, TWO_PI);
  } else if (face == 0) {
    ellipse(-9, -6, 7, 7);
    ellipse(9, -6, 7, 7);
    noFill();
    arc(0, 3, 20, 14, 0, PI);
  } else if (face == 1) {
    rect(0, -6, 32, 9);
    noFill();
    arc(0, 5, 16, 10, 0, PI);
  } else {
    ellipse(-9, -4, 6, 6);
    ellipse(9, -4, 6, 6);
    line(-15, -13, -4, -8);
    line(15, -13, 4, -8);
    noFill();
    arc(0, 12, 16, 10, PI, TWO_PI);
  }
}

void keyPressed() {
  if (key == 'f' || key == 'F') face = (face + 1) % 3;
  if (key == ' ' && gameOver) resetGame();
}

void mousePressed() {
  if (gameOver) resetGame();
}

