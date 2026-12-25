<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tienda Viveresía // Control POS</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Orbitron:wght@600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #070b14;
      --surface: rgba(16, 24, 40, 0.78);
      --border: rgba(56, 189, 248, 0.22);
      --accent: #38bdf8;
      --accent-2: #10b981;
      --danger: #f43f5e;
      --text: #e2e8f0;
      --muted: #94a3b8;
    }

    * { box-sizing: border-box; }
    body {
      font-family: 'Inter', sans-serif;
      margin: 0;
      padding: 24px 16px 48px;
      color: var(--text);
      background:
        radial-gradient(circle at 15% 15%, rgba(56, 189, 248, 0.14), transparent 40%),
        radial-gradient(circle at 85% 10%, rgba(16, 185, 129, 0.12), transparent 35%),
        var(--bg);
      min-height: 100vh;
    }

    .container { max-width: 1080px; margin: 0 auto; }

    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 20px;
    }

    h1 {
      font-family: 'Orbitron', sans-serif;
      margin: 0;
      font-size: 1.65rem;
      letter-spacing: 0.04em;
      background: linear-gradient(90deg, #38bdf8, #34d399);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .badge-loc {
      font-size: 0.8rem;
      color: var(--accent-2);
      background: rgba(16, 185, 129, 0.12);
      border: 1px solid rgba(16, 185, 129, 0.35);
      padding: 6px 12px;
      border-radius: 999px;
      font-weight: 600;
    }

    .kpis {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 14px;
      margin-bottom: 20px;
    }

    .kpi {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      backdrop-filter: blur(12px);
    }

    .kpi span { font-size: 0.78rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.06em; }
    .kpi strong { display: block; font-size: 1.55rem; margin-top: 6px; font-family: 'Orbitron', sans-serif; }
    .kpi.alerta strong { color: var(--danger); }

    .tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 16px;
    }

    .tabs button {
      padding: 11px 20px;
      cursor: pointer;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      border-radius: 10px;
      font-weight: 600;
      transition: all 0.2s ease;
    }

    .tabs button:hover,
    .tabs button.activo {
      border-color: var(--accent);
      background: rgba(56, 189, 248, 0.16);
      box-shadow: 0 0 18px rgba(56, 189, 248, 0.22);
      color: #fff;
    }

    .card {
      background: var(--surface);
      padding: 22px;
      border-radius: 16px;
      border: 1px solid var(--border);
      backdrop-filter: blur(14px);
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.35);
      animation: fadeIn 0.25s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    h2 { margin-top: 0; font-size: 1.15rem; color: #fff; }

    form.grid-form {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 10px;
      margin-bottom: 14px;
    }

    .input-group {
      display: flex;
      gap: 6px;
      align-items: center;
    }

    input, select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid rgba(148, 163, 184, 0.28);
      background: rgba(15, 23, 42, 0.85);
      color: #fff;
      font-size: 0.92rem;
      outline: none;
    }

    input:focus, select:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.15);
    }

    .scanner-box {
      background: rgba(15, 23, 42, 0.65);
      border: 1px dashed rgba(56, 189, 248, 0.45);
      border-radius: 12px;
      padding: 14px;
      margin-bottom: 16px;
    }

    .scanner-box label {
      display: block;
      font-size: 0.8rem;
      color: var(--accent);
      font-weight: 600;
      margin-bottom: 8px;
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }

    #reader-container {
      margin-top: 12px;
      border-radius: 12px;
      overflow: hidden;
      border: 1px solid var(--accent);
      background: #000;
      max-width: 420px;
    }

    .btn-primary {
      padding: 10px 18px;
      border: none;
      border-radius: 8px;
      background: linear-gradient(135deg, #0ea5e9, #10b981);
      color: #031018;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.2s ease;
      white-space: nowrap;
    }

    .btn-primary:hover {
      transform: translateY(-1px);
      box-shadow: 0 0 20px rgba(16, 185, 129, 0.38);
    }

    .btn-secondary {
      padding: 9px 14px;
      border: 1px solid rgba(56, 189, 248, 0.45);
      border-radius: 8px;
      background: rgba(56, 189, 248, 0.1);
      color: var(--accent);
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }

    .btn-secondary:hover { background: rgba(56, 189, 248, 0.2); }

    .btn-danger {
      padding: 9px 14px;
      border: 1px solid rgba(244, 63, 94, 0.45);
      border-radius: 8px;
      background: rgba(244, 63, 94, 0.14);
      color: #fda4af;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin: 14px 0 8px;
    }

    .toolbar input { max-width: 320px; }

    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; margin-top: 8px; }
    th, td { border-bottom: 1px solid rgba(148, 163, 184, 0.15); padding: 11px 10px; text-align: left; }
    th { font-size: 0.78rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--muted); }
    tr:hover td { background: rgba(56, 189, 248, 0.05); }

    .bajo { color: var(--danger); font-weight: 700; }
    .ok { color: var(--accent-2); font-weight: 600; }

    .pos-grid {
      display: grid;
      grid-template-columns: 2fr 1fr auto;
      gap: 12px;
      align-items: center;
    }

    @media (max-width: 640px) {
      .pos-grid { grid-template-columns: 1fr; }
    }

    #estado-venta {
      margin-top: 14px;
      padding: 12px;
      border-radius: 8px;
      background: rgba(16, 185, 129, 0.12);
      border: 1px solid rgba(16, 185, 129, 0.35);
      color: #6ee7b7;
      font-weight: 600;
      display: none;
    }

    #estado-venta.error {
      background: rgba(244, 63, 94, 0.14);
      border-color: rgba(244, 63, 94, 0.45);
      color: #fda4af;
    }

    #lista-alertas { list-style: none; padding: 0; margin: 0; display: grid; gap: 10px; }
    #lista-alertas li {
      padding: 12px 14px;
      border-radius: 10px;
      background: rgba(244, 63, 94, 0.12);
      border: 1px solid rgba(244, 63, 94, 0.35);
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>TIENDA VIVERESÍA</h1>
      <span class="badge-loc">● Pifo, Ecuador // POS + Código de Barras</span>
    </header>

    <div class="kpis">
      <div class="kpi">
        <span>Productos registrados</span>
        <strong id="kpi-total">0</strong>
      </div>
      <div class="kpi">
        <span>Valor en inventario</span>
        <strong id="kpi-valor">$0.00</strong>
      </div>
      <div class="kpi alerta">
        <span>Alertas de stock bajo</span>
        <strong id="kpi-alertas">0</strong>
      </div>
    </div>

    <div class="tabs">
      <button type="button" id="tab-inventario" class="activo" onclick="mostrarVista('inventario')">Inventario</button>
      <button type="button" id="tab-caja" onclick="mostrarVista('caja')">Caja (POS)</button>
      <button type="button" id="tab-alertas" onclick="mostrarVista('alertas')">Alertas y Pedidos</button>
    </div>

    <section id="vista-inventario" class="card">
      <h2>Nuevo producto</h2>
      <form id="form-producto" class="grid-form">
        <div class="input-group">
          <input id="codigo" placeholder="Código de barras" />
          <button type="button" class="btn-secondary" title="Escanear con cámara" onclick="abrirCamara('inventario')">📷</button>
        </div>
        <input id="nombre" placeholder="Nombre del producto" required />
        <input id="categoria" placeholder="Categoría (víveres, bebidas...)" />
        <input id="compra" type="number" step="0.01" placeholder="Precio compra ($)" required />
        <input id="venta" type="number" step="0.01" placeholder="Precio venta ($)" required />
        <input id="stock" type="number" placeholder="Stock actual" required />
        <input id="minimo" type="number" value="5" placeholder="Stock mínimo" required />
        <button type="submit" class="btn-primary">Guardar producto</button>
      </form>

      <div class="toolbar">
        <input id="buscador" type="text" placeholder="Buscar por nombre, categoría o código..." oninput="renderizarInventario()" />
        <button type="button" class="btn-secondary" onclick="cargarCatalogoPifo()">+ Cargar catálogo Pifo (16 productos)</button>
      </div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Producto</th>
              <th>Categoría</th>
              <th>Código</th>
              <th>Venta</th>
              <th>Stock</th>
              <th>Mínimo</th>
            </tr>
          </thead>
          <tbody id="tabla-inventario"></tbody>
        </table>
      </div>
    </section>

    <section id="vista-caja" class="card" style="display:none;">
      <h2>Caja rápida (POS)</h2>

      <div class="scanner-box">
        <label for="scan-input">Escáner de código de barras (Pistola USB o Cámara)</label>
        <div class="input-group">
          <input id="scan-input" type="text" placeholder="Escanea aquí y presiona Enter..." autocomplete="off" />
          <button type="button" class="btn-secondary" onclick="abrirCamara('caja')">📷 Usar cámara</button>
        </div>
      </div>

      <div class="pos-grid">
        <select id="select-producto"></select>
        <input id="cantidad-venta" type="number" min="1" value="1" />
        <button type="button" class="btn-primary" onclick="registrarVenta()">Cobrar y descontar</button>
      </div>

      <div id="estado-venta"></div>
    </section>

    <section id="vista-alertas" class="card" style="display:none;">
      <h2>Productos por reponer</h2>
      <ul id="lista-alertas"></ul>
    </section>

    <div id="modal-camara" class="card" style="display:none; margin-top: 16px;">
      <div style="display:flex; justify-content:space-between; align-items:center; gap:10px;">
        <h2 style="margin:0;">Escáner de cámara activo</h2>
        <button type="button" class="btn-danger" onclick="cerrarCamara()">Cerrar cámara</button>
      </div>
      <div id="reader-container"></div>
    </div>
  </div>

  <script>
    const SUPABASE_URL = 'https://rckpiohvubvgsutafbpb.supabase.co';
    const SUPABASE_ANON_KEY = 'sb_publishable_OjUacUTsIug8MjnL0y9d4A_7mJr9sjT';
    const db = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

    let productosCache = [];
    let html5QrCode = null;
    let modoCamara = 'caja';

    const CATALOGO_PIFO = [
      { codigo_barras: 'PIFO-001', nombre: 'Arroz flor 1 kg', categoria: 'víveres', precio_compra: 1.30, precio_venta: 1.60, stock_actual: 25, stock_minimo: 6 },
      { codigo_barras: 'PIFO-002', nombre: 'Azúcar blanca 1 kg', categoria: 'víveres', precio_compra: 0.95, precio_venta: 1.20, stock_actual: 20, stock_minimo: 5 },
      { codigo_barras: 'PIFO-003', nombre: 'Aceite de cocina 1 L', categoria: 'víveres', precio_compra: 2.40, precio_venta: 3.00, stock_actual: 15, stock_minimo: 4 },
      { codigo_barras: 'PIFO-004', nombre: 'Sal refinada 1 kg', categoria: 'víveres', precio_compra: 0.28, precio_venta: 0.40, stock_actual: 18, stock_minimo: 5 },
      { codigo_barras: 'PIFO-005', nombre: 'Harina de trigo 1 kg', categoria: 'víveres', precio_compra: 1.35, precio_venta: 1.72, stock_actual: 12, stock_minimo: 4 },
      { codigo_barras: 'PIFO-006', nombre: 'Leche entera funda 1 L', categoria: 'lácteos', precio_compra: 0.88, precio_venta: 1.10, stock_actual: 20, stock_minimo: 6 },
      { codigo_barras: 'PIFO-007', nombre: 'Huevos docena (12 u.)', categoria: 'lácteos', precio_compra: 1.85, precio_venta: 2.35, stock_actual: 10, stock_minimo: 4 },
      { codigo_barras: 'PIFO-008', nombre: 'Huevos cubeta (30 u.)', categoria: 'lácteos', precio_compra: 3.80, precio_venta: 4.75, stock_actual: 8, stock_minimo: 3 },
      { codigo_barras: 'PIFO-009', nombre: 'Fideo tallarín 400 g', categoria: 'víveres', precio_compra: 0.65, precio_venta: 0.85, stock_actual: 24, stock_minimo: 6 },
      { codigo_barras: 'PIFO-010', nombre: 'Atún en aceite 170 g', categoria: 'enlatados', precio_compra: 1.25, precio_venta: 1.65, stock_actual: 18, stock_minimo: 5 },
      { codigo_barras: 'PIFO-011', nombre: 'Agua sin gas 600 ml', categoria: 'bebidas', precio_compra: 0.25, precio_venta: 0.50, stock_actual: 30, stock_minimo: 8 },
      { codigo_barras: 'PIFO-012', nombre: 'Gaseosa personal 500 ml', categoria: 'bebidas', precio_compra: 0.45, precio_venta: 0.65, stock_actual: 24, stock_minimo: 6 },
      { codigo_barras: 'PIFO-013', nombre: 'Papas fritas / Chifles', categoria: 'snacks', precio_compra: 0.35, precio_venta: 0.50, stock_actual: 25, stock_minimo: 6 },
      { codigo_barras: 'PIFO-014', nombre: 'Detergente en polvo 500 g', categoria: 'limpieza', precio_compra: 1.10, precio_venta: 1.45, stock_actual: 14, stock_minimo: 4 },
      { codigo_barras: 'PIFO-015', nombre: 'Papel higiénico (4 rollos)', categoria: 'limpieza', precio_compra: 1.40, precio_venta: 1.90, stock_actual: 12, stock_minimo: 4 },
      { codigo_barras: 'PIFO-016', nombre: 'Jabón de baño unidad', categoria: 'cuidado personal', precio_compra: 0.60, precio_venta: 0.85, stock_actual: 20, stock_minimo: 5 }
    ];

    function mostrarEstado(texto, esError = false) {
      const estado = document.getElementById('estado-venta');
      estado.style.display = 'block';
      estado.classList.toggle('error', esError);
      estado.textContent = texto;
    }

    function mostrarVista(vista) {
      ['inventario', 'caja', 'alertas'].forEach(v => {
        document.getElementById(`vista-${v}`).style.display = v === vista ? 'block' : 'none';
        document.getElementById(`tab-${v}`).classList.toggle('activo', v === vista);
      });
      if (vista === 'caja') {
        setTimeout(() => document.getElementById('scan-input').focus(), 100);
      } else {
        cerrarCamara();
      }
    }

    function renderizarInventario() {
      const filtro = (document.getElementById('buscador').value || '').toLowerCase();
      const tbody = document.getElementById('tabla-inventario');
      tbody.innerHTML = '';

      productosCache
        .filter(p =>
          p.nombre.toLowerCase().includes(filtro) ||
          (p.categoria || '').toLowerCase().includes(filtro) ||
          (p.codigo_barras || '').toLowerCase().includes(filtro)
        )
        .forEach(p => {
          const esBajo = p.stock_actual <= p.stock_minimo;
          tbody.innerHTML += `<tr>
            <td><strong>${p.nombre}</strong></td>
            <td>${p.categoria || 'general'}</td>
            <td>${p.codigo_barras || '-'}</td>
            <td>$${Number(p.precio_venta).toFixed(2)}</td>
            <td class="${esBajo ? 'bajo' : 'ok'}">${p.stock_actual}</td>
            <td>${p.stock_minimo}</td>
          </tr>`;
        });
    }

    async function cargarProductos() {
      const { data, error } = await db.from('productos').select('*').order('nombre');
      if (error) return alert('Error cargando inventario: ' + error.message);
      productosCache = data || [];

      const select = document.getElementById('select-producto');
      const alertas = document.getElementById('lista-alertas');
      select.innerHTML = '';
      alertas.innerHTML = '';

      let valorTotal = 0;
      let totalAlertas = 0;

      if (!productosCache.length) {
        select.innerHTML = '<option value="">Sin productos cargados</option>';
      }

      productosCache.forEach(p => {
        const esBajo = p.stock_actual <= p.stock_minimo;
        valorTotal += Number(p.precio_venta) * Number(p.stock_actual);
        select.innerHTML += `<option value="${p.id}">${p.nombre} — $${Number(p.precio_venta).toFixed(2)} (Stock: ${p.stock_actual})</option>`;
        if (esBajo) {
          totalAlertas++;
          alertas.innerHTML += `<li><strong>${p.nombre}</strong>: quedan <b>${p.stock_actual}</b> unidades (mínimo ${p.stock_minimo})</li>`;
        }
      });

      if (!totalAlertas) {
        alertas.innerHTML = '<li style="background: rgba(16,185,129,0.12); border-color: rgba(16,185,129,0.35);">Todo el stock está por encima del mínimo.</li>';
      }

      document.getElementById('kpi-total').textContent = productosCache.length;
      document.getElementById('kpi-valor').textContent = '$' + valorTotal.toFixed(2);
      document.getElementById('kpi-alertas').textContent = totalAlertas;

      renderizarInventario();
    }

    async function procesarCodigoEscaneado(codigoRaw) {
      const codigo = (codigoRaw || '').trim();
      if (!codigo) return;

      const prod = productosCache.find(p => (p.codigo_barras || '').toLowerCase() === codigo.toLowerCase());
      if (!prod) {
        mostrarEstado(`Código "${codigo}" no encontrado en el inventario.`, true);
        return;
      }

      document.getElementById('select-producto').value = prod.id;
      await registrarVenta(prod.id);
    }

    document.getElementById('scan-input').addEventListener('keydown', async (e) => {
      if (e.key === 'Enter') {
        e.preventDefault();
        const input = e.target;
        const val = input.value;
        input.value = '';
        await procesarCodigoEscaneado(val);
        input.focus();
      }
    });

    async function abrirCamara(modo) {
      modoCamara = modo;
      const modal = document.getElementById('modal-camara');
      modal.style.display = 'block';

      if (!html5QrCode) {
        html5QrCode = new Html5Qrcode('reader-container');
      }

      try {
        await html5QrCode.start(
          { facingMode: 'environment' },
          { fps: 10, qrbox: { width: 250, height: 150 } },
          async (decodedText) => {
            await cerrarCamara();
            if (modoCamara === 'inventario') {
              document.getElementById('codigo').value = decodedText.trim();
              document.getElementById('nombre').focus();
            } else {
              await procesarCodigoEscaneado(decodedText);
            }
          }
        );
      } catch (err) {
        modal.style.display = 'none';
        alert('No se pudo abrir la cámara. Asegúrate de dar permisos de cámara o usa una pistola USB. Detalle: ' + err);
      }
    }

    async function cerrarCamara() {
      const modal = document.getElementById('modal-camara');
      modal.style.display = 'none';
      if (html5QrCode && html5QrCode.isScanning) {
        try {
          await html5QrCode.stop();
        } catch (e) {}
      }
    }

    async function cargarCatalogoPifo() {
      const existentes = new Set(productosCache.map(p => (p.nombre || '').toLowerCase()));
      const nuevos = CATALOGO_PIFO.filter(item => !existentes.has(item.nombre.toLowerCase()));
      if (!nuevos.length) {
        alert('Todos los productos del catálogo de Pifo ya están cargados.');
        return;
      }
      const { error } = await db.from('productos').insert(nuevos);
      if (error) return alert('Error cargando catálogo: ' + error.message);
      alert(`Se cargaron ${nuevos.length} productos con precios de referencia de Pifo.`);
      cargarProductos();
    }

    document.getElementById('form-producto').addEventListener('submit', async (e) => {
      e.preventDefault();
      const payload = {
        codigo_barras: document.getElementById('codigo').value.trim() || null,
        nombre: document.getElementById('nombre').value.trim(),
        categoria: document.getElementById('categoria').value.trim() || 'general',
        precio_compra: Number(document.getElementById('compra').value),
        precio_venta: Number(document.getElementById('venta').value),
        stock_actual: Number(document.getElementById('stock').value),
        stock_minimo: Number(document.getElementById('minimo').value)
      };
      const { error } = await db.from('productos').insert(payload);
      if (error) return alert('Error al guardar: ' + error.message);
      e.target.reset();
      cargarProductos();
    });

    async function registrarVenta(idForzado = null) {
      const productoId = idForzado || document.getElementById('select-producto').value;
      const cantidad = Number(document.getElementById('cantidad-venta').value);
      const prod = productosCache.find(p => String(p.id) === String(productoId));

      if (!prod) {
        mostrarEstado('Selecciona un producto válido primero.', true);
        return;
      }
      if (!Number.isFinite(cantidad) || cantidad <= 0) {
        mostrarEstado('Ingresa una cantidad mayor a 0.', true);
        return;
      }

      const total = Number(prod.precio_venta) * cantidad;
      const { data: venta, error: errVenta } = await db
        .from('ventas')
        .insert({ total, metodo_pago: 'efectivo' })
        .select()
        .single();
      if (errVenta) return alert('Error en venta: ' + errVenta.message);

      const { error: errDetalle } = await db.from('detalle_ventas').insert({
        venta_id: venta.id,
        producto_id: prod.id,
        cantidad,
        precio_unitario: prod.precio_venta,
        subtotal: total
      });
      if (errDetalle) return alert('Error en detalle de venta: ' + errDetalle.message);

      const nuevoStock = Math.max(0, prod.stock_actual - cantidad);
      const { error: errStock } = await db
        .from('productos')
        .update({ stock_actual: nuevoStock })
        .eq('id', prod.id);
      if (errStock) return alert('Error actualizando stock: ' + errStock.message);

      mostrarEstado(`Venta registrada: ${cantidad} x ${prod.nombre} ($${total.toFixed(2)}) — Nuevo stock: ${nuevoStock}`);
      await cargarProductos();
    }

    cargarProductos();
  </script>
</body>
</html>
