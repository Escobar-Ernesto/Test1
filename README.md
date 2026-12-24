# Test1
Test 1 vibe code
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>MVP Pozo Mutuo - Eventos Locales</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 720px; margin: 24px auto; padding: 0 16px; background: #f5f6f8; color: #181a1f; }
    .card { background: #fff; border-radius: 12px; padding: 16px; margin-bottom: 14px; box-shadow: 0 1px 4px rgba(0,0,0,.08); }
    .row { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 8px; }
    input, select, button { padding: 10px 12px; border-radius: 8px; border: 1px solid #cbd5e1; font-size: 15px; }
    button { background: #0f172a; color: #fff; border: none; cursor: pointer; font-weight: 600; }
    button.secondary { background: #334155; }
    table { width: 100%; border-collapse: collapse; margin-top: 10px; }
    th, td { text-align: left; padding: 8px; border-bottom: 1px solid #e2e8f0; }
    .muted { color: #64748b; font-size: 14px; }
  </style>
</head>
<body>
  <h1>MVP Pozo Mutuo (Prueba)</h1>
  <p class="muted">Simulador sin dinero real. El pago se calcula al cerrar con el pozo neto.</p>

  <div class="card">
    <strong>Saldo disponible:</strong> Gs. <span id="saldo">1.000.000</span>
    <span class="muted" style="margin-left:12px;">Comisión (rake):</span>
    <select id="rake" onchange="render()">
      <option value="0.10">10%</option>
      <option value="0.15" selected>15%</option>
      <option value="0.20">20%</option>
    </select>
  </div>

  <div class="card">
    <h2>Evento: Carrera 3 - 400m (Cancha Local)</h2>
    <div class="row">
      <select id="competidor">
        <option value="A">Caballo A - Relámpago</option>
        <option value="B">Caballo B - Guarania</option>
        <option value="C">Caballo C - Tormenta</option>
      </select>
      <input id="monto" type="number" min="10000" step="10000" value="50000" placeholder="Monto Gs." />
      <button onclick="apostar()">Apostar</button>
    </div>

    <table>
      <thead>
        <tr><th>Competidor</th><th>Pozo en opción</th><th>Cuota estimada</th><th>Liquidar ganador</th></tr>
      </thead>
      <tbody id="tabla"></tbody>
    </table>
    <p class="muted" id="resumen"></p>
  </div>

  <div class="card">
    <h3>Tickets emitidos</h3>
    <ul id="tickets"></ul>
  </div>

  <script>
    const nombres = { A: "Caballo A", B: "Caballo B", C: "Caballo C" };
    let saldo = 1000000;
    let pozos = { A: 0, B: 0, C: 0 };
    let tickets = [];
    let cerrado = false;

    const fmt = n => Math.round(n).toLocaleString("es-PY");

    function apostar() {
      if (cerrado) return alert("Evento ya liquidado. Recarga para otra prueba.");
      const comp = document.getElementById("competidor").value;
      const monto = Number(document.getElementById("monto").value);
      if (!monto || monto <= 0 || monto > saldo) return alert("Monto inválido o saldo insuficiente.");
      saldo -= monto;
      pozos[comp] += monto;
      tickets.push({ id: "T-" + (tickets.length + 1), comp, monto });
      render();
    }

    function liquidar(ganador) {
      if (cerrado) return;
      const rake = Number(document.getElementById("rake").value);
      const total = pozos.A + pozos.B + pozos.C;
      const neto = total * (1 - rake);
      const pozoGanador = pozos[ganador];
      if (pozoGanador === 0) return alert("Nadie apostó al ganador seleccionado.");
      const cuota = neto / pozoGanador;
      let pagadoUsuario = 0;
      tickets.forEach(t => { if (t.comp === ganador) pagadoUsuario += t.monto * cuota; });
      saldo += pagadoUsuario;
      cerrado = true;
      alert(`Ganador: ${nombres[ganador]}\nPozo total: Gs. ${fmt(total)}\nComisión casa: Gs. ${fmt(total * rake)}\nCuota final: ${cuota.toFixed(2)}x\nTu cobro: Gs. ${fmt(pagadoUsuario)}`);
      render();
    }

    function render() {
      document.getElementById("saldo").textContent = fmt(saldo);
      const rake = Number(document.getElementById("rake").value);
      const total = pozos.A + pozos.B + pozos.C;
      const neto = total * (1 - rake);
      const tbody = document.getElementById("tabla");
      tbody.innerHTML = "";
      ["A", "B", "C"].forEach(k => {
        const cuota = pozos[k] > 0 ? (neto / pozos[k]).toFixed(2) + "x" : "-";
        tbody.innerHTML += `<tr>
          <td>${nombres[k]}</td>
          <td>Gs. ${fmt(pozos[k])}</td>
          <td>${cuota}</td>
          <td><button class="secondary" onclick="liquidar('${k}')">Ganó ${k}</button></td>
        </tr>`;
      });
      document.getElementById("resumen").textContent =
        `Pozo bruto: Gs. ${fmt(total)} | Comisión (${rake*100}%): Gs. ${fmt(total*rake)} | Pozo neto: Gs. ${fmt(neto)}`;
      document.getElementById("tickets").innerHTML =
        tickets.map(t => `<li>${t.id}: Gs. ${fmt(t.monto)} a ${nombres[t.comp]}</li>`).join("") || "<li class='muted'>Sin apuestas aún.</li>";
    }
    render();
  </script>
</body>
</html>
