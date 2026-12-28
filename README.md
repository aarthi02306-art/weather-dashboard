<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Weather Dashboard</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main>
    <h1>Weather Dashboard</h1>
    <form id="search">
      <input id="city" type="search" placeholder="Enter city name" aria-label="City name" required>
      <button>Search</button>
    </form>
    <p id="status" role="status"></p>

    <section id="weather" hidden>
      <h2 id="place"></h2>
      <p id="temp"></p>
      <p id="condition"></p>
      <dl>
        <div><dt>Feels like</dt><dd id="feels"></dd></div>
        <div><dt>Humidity</dt><dd id="humidity"></dd></div>
        <div><dt>Wind speed</dt><dd id="wind"></dd></div>
      </dl>
      <h3>5-day forecast</h3>
      <ul id="forecast"></ul>
    </section>
  </main>
  <script src="script.js"></script>
</body>
</html>
