<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<title>Pinball</title>
<style>
  body { margin: 0; background: #fff; overflow: hidden; touch-action: none; font-family: monospace; }
  canvas { display: block; margin: 0 auto; background: #fff; border: 2px solid #000; }
  #p { text-align: center; font-size: 24px; padding: 6px; background: #000; color: #fff; }
</style>
</head>
<body>
<div id="p">Pontos: 0</div>
<canvas id="c" width="360" height="560"></canvas>
<script>
const c = document.getElementById('c');
const g = c.getContext('2d');
const W = c.width, H = c.height;
const PW = 90, PH = 12, S = 5, META = 10;
let px = W / 2 - PW / 2;   // barra do jogador (embaixo)
let ax = W / 2 - PW / 2;   // barra do computador (em cima)
let pts = 0, venceu = false;
let b = { x: W / 2, y: H / 2, r: 8, vx: 0, vy: S };

function mover(e) {
  const rect = c.getBoundingClientRect();
  const cx = (e.tou
