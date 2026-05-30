void handleRoot() {
  String html = "<html><head><meta charset='UTF-8'><style>";
  // Estilo CSS industrial: Negro y Amarillo Caterpillar
  html += "body { background-color: #000000; color: #FFD700; font-family: 'Arial Black', sans-serif; text-align: center; margin: 0; padding: 20px; }";
  html += "h1 { border-bottom: 4px solid #FFD700; padding-bottom: 10px; color: #FFD700; }";
  html += ".panel-datos { background-color: #1a1a1a; border: 3px solid #FFD700; padding: 20px; margin: 20px auto; width: 90%; max-width: 400px; border-radius: 8px; box-shadow: 0 0 15px #FFD70055; }";
  html += "p { font-size: 18px; margin: 10px 0; }";
  html += "b { color: #ffffff; }"; // El texto descriptivo en blanco para contraste
  html += "</style></head><body>";
  
  html += "<h1>RAVTOR 16 - CONTROL</h1>";
  html += "<div class='panel-datos'>";
  html += "<p><b>Modo:</b> " + modoActual + "</p>";
  html += "<p><b>Obstáculo:</b> " + estadoObstaculo + "</p>";
  html += "<p>Distancia Delantera: " + String(distanciaDelantera) + " cm</p>";
  html += "<p>Distancia Trasera: " + String(distanciaTrasera) + " cm</p>";
  html += "</div>";
  
  // Refresco automático para mantener los datos al día
  html += "<script>setTimeout(function(){location.reload();}, 1000);</script>";
  html += "</body></html>";
  
  server.send(200, "text/html", html);
}