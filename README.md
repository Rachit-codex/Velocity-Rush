# Velocity-Rush
Velocity Rush is a fast-paced endless runner where you control a runner sprinting through a futuristic track filled with obstacles. Jump, dodge, and collect energy coins while the speed keeps increasing. With simple controls and addictive gameplay, your goal is to survive longer and beat your high score.
flutter create velocity_rush
cd velocity_rushflutter 
pub add flame
import 'package:flame/game.dart';
import 'package:flutter/material.dart';
import 'game/runner_game.dart';

void main() {
  runApp(GameWidget(game: RunnerGame()));
}
import 'package:flame/game.dart';
import 'player.dart';
import 'obstacle.dart';

class RunnerGame extends FlameGame {
  late Player player;

  @override
  Future<void> onLoad() async {
    player = Player();
    add(player);

    add(Obstacle());
  }
}
import 'package:flame/components.dart';
import 'package:flutter/material.dart';

class Player extends RectangleComponent {
  double velocityY = 0;
  final double gravity = 800;
  final double jumpForce = -300;

  Player() {
    size = Vector2(50, 50);
    position = Vector2(100, 300);
    paint = Paint()..color = Colors.blue;
  }

  @override
  void update(double dt) {
    super.update(dt);

    velocityY += gravity * dt;
    position.y += velocityY * dt;

    // Ground collision
    if (position.y >= 300) {
      position.y = 300;
      velocityY = 0;
    }
  }

  void jump() {
    if (position.y >= 300) {
      velocityY = jumpForce;
    }
  }
}
@override
void onTap() {
  player.jump();
}
import 'package:flame/components.dart';
import 'package:flutter/material.dart';

class Obstacle extends RectangleComponent {
  double speed = 200;

  Obstacle() {
    size = Vector2(40, 40);
    position = Vector2(800, 300);
    paint = Paint()..color = Colors.red;
  }

  @override
  void update(double dt) {
    super.update(dt);

    position.x -= speed * dt;

    // Reset position
    if (position.x < -50) {
      position.x = 800;
    }
  }
}
@override
void update(double dt) {
  super.update(dt);

  children.whereType<Obstacle>().forEach((obstacle) {
    if (player.toRect().overlaps(obstacle.toRect())) {
      pauseEngine();
      print("Game Over");
    }
  });
}
double score = 0;

@override
void update(double dt) {
  super.update(dt);

  score += dt * 10;
}
@override
void render(Canvas canvas) {
  super.render(canvas);

  final textPainter = TextPainter(
    text: TextSpan(
      text: "Score: ${score.toInt()}",
      style: TextStyle(color: Colors.white, fontSize: 24),
    ),
    textDirection: TextDirection.ltr,
  );

  textPainter.layout();
  textPainter.paint(canvas, Offset(20, 20));
}
