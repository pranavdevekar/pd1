<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Football League Table</title>
  <style>
    body { font: 16px Arial, sans-serif; max-width: 760px; margin: 40px auto; padding: 0 16px; }
    form { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 24px; }
    input, button { padding: 10px; }
    input[type="text"] { width: 140px; }
    input[type="number"] { width: 65px; }
    table { border-collapse: collapse; width: 100%; }
    th, td { border-bottom: 1px solid #ddd; padding: 10px; text-align: center; }
    th:nth-child(2), td:nth-child(2) { text-align: left; }
    th { background: #f2f2f2; }
  </style>
</head>
<body>
  <h1>Football League Table</h1>

  <form id="match-form">
    <input id="home-team" type="text" placeholder="Home team" required>
    <input id="home-score" type="number" min="0" placeholder="Score" required>
    <span>–</span>
    <input id="away-score" type="number" min="0" placeholder="Score" required>
    <input id="away-team" type="text" placeholder="Away team" required>
    <button type="submit">Add result</button>
  </form>

  <table>
    <thead>
      <tr>
        <th>#</th><th>Team</th><th>MP</th><th>W</th><th>D</th>
        <th>L</th><th>GF</th><th>GA</th><th>GD</th><th>Pts</th>
      </tr>
    </thead>
    <tbody id="standings"></tbody>
  </table>

  <script>
    const teams = {};

    function getTeam(name) {
      const key = name.trim();
      if (!teams[key]) {
        teams[key] = { name: key, mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0 };
      }
      return teams[key];
    }

    function recordMatch(team, goalsFor, goalsAgainst) {
      team.mp++;
      team.gf += goalsFor;
      team.ga += goalsAgainst;

      if (goalsFor > goalsAgainst) {
        team.w++;
        team.pts += 3;
      } else if (goalsFor === goalsAgainst) {
        team.d++;
        team.pts++;
      } else {
        team.l++;
      }
    }

    function renderTable() {
      const sorted = Object.values(teams).sort((a, b) =>
        b.pts - a.pts ||
        (b.gf - b.ga) - (a.gf - a.ga) ||
        b.gf - a.gf ||
        a.name.localeCompare(b.name)
      );

      document.getElementById("standings").innerHTML = sorted.map((team, index) => `
        <tr>
          <td>${index + 1}</td>
          <td>${team.name}</td>
          <td>${team.mp}</td>
          <td>${team.w}</td>
          <td>${team.d}</td>
          <td>${team.l}</td>
          <td>${team.gf}</td>
          <td>${team.ga}</td>
          <td>${team.gf - team.ga}</td>
          <td><strong>${team.pts}</strong></td>
        </tr>
      `).join("");
    }

    document.getElementById("match-form").addEventListener("submit", event => {
      event.preventDefault();

      const homeName = document.getElementById("home-team").value.trim();
      const awayName = document.getElementById("away-team").value.trim();
      const homeScore = Number(document.getElementById("home-score").value);
      const awayScore = Number(document.getElementById("away-score").value);

      if (homeName.toLowerCase() === awayName.toLowerCase()) {
        alert("A team can't play itself.");
        return;
      }

      recordMatch(getTeam(homeName), homeScore, awayScore);
      recordMatch(getTeam(awayName), awayScore, homeScore);
      renderTable();
      event.target.reset();
    });
  </script>
</body>
</html>
