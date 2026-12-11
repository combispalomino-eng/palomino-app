[app.js](https://github.com/user-attachments/files/36240236/app.js)
const SUPABASE_URL = 'https://goqexgdtyosgpqnplswz.supabase.co';
const SUPABASE_KEY = 'sb_publishable_Vhb7jcFvgwpm0Odgl-8ZGg_BFi0P3f0';
const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);

let state = {
  session: null,
  tab: 'inicio',
  personas: [],
  vehiculos: [],
  pagos: [],
  prestamos: [],
  mantenimientos: [],
  checklists: [],
  movimientos: [],
  expedientes: [],
  config: { pin_admin: '1234', nombre_admin: 'Quique' },
  selectedVehiculoId: null,
  searchQuery: '',
  loading: false
};

const HOY = new Date().toISOString().slice(0, 10);

async function loadAllData() {
  state.loading = true;
  render();
  try {
    const [cfg, per, veh, pag, pre, man, chk, mov, exp] = await Promise.all([
      db.from('config_app').select('*').eq('id', 1).single(),
      db.from('personas').select('*').order('nombre'),
      db.from('vehiculos').select('*').order('unidad'),
      db.from('pagos_cuotas').select('*').order('fecha', { ascending: false }),
      db.from('prestamos').select('*').order('fecha', { ascending: false }),
      db.from('mantenimientos').select('*').order('fecha', { ascending: false }),
      db.from('checklists').select('*').order('fecha', { ascending: false }),
      db.from('movimientos_financieros').select('*').order('fecha', { ascending: false }),
      db.from('expediente_documentos').select('*').order('fecha_documento', { ascending: false })
    ]);
    if (cfg.data) state.config = cfg.data;
    state.personas = per.data || [];
    state.vehiculos = veh.data || [];
    state.pagos = pag.data || [];
    state.prestamos = pre.data || [];
    state.mantenimientos = man.data || [];
    state.checklists = chk.data || [];
    state.movimientos = mov.data || [];
    state.expedientes = exp.data || [];
  } catch (err) {
    console.error('Error conectando a Supabase:', err);
    alert('No se pudo conectar con la base de datos. Verifica tu SUPABASE_URL.');
  } finally {
    state.loading = false;
    render();
  }
}

async function uploadFile(file, folder) {
  if (!file || !file.size) return null;
  const ext = file.name.split('.').pop();
  const path = `${folder}/${Date.now()}_${Math.random().toString(36).slice(2)}.${ext}`;
  const { error } = await db.storage.from('comprobantes').upload(path, file);
  if (error) { alert('Error subiendo archivo: ' + error.message); return null; }
  const { data } = db.storage.from('comprobantes').getPublicUrl(path);
  return data.publicUrl;
}

function calcularCuotaEsperada(vehiculo, fechaStr, tipoDia = 'normal') {
  if (!vehiculo || vehiculo.grupo !== 'trabajo') return 0;
  if (tipoDia === 'descanso' || tipoDia === 'taller') return 0;
  if (tipoDia === 'troncal') return Number(vehiculo.cuota_troncal || 0);
  const d = new Date(fechaStr + 'T12:00:00');
  const esDomingo = d.getDay() === 0;
  if (vehiculo.unidad === 'R-0309' && esDomingo) {
    const ref = new Date('2026-12-06T12:00:00');
    const diffWeeks = Math.round((d - ref) / (7 * 24 * 60 * 60 * 1000));
    return Math.abs(diffWeeks % 2) === 0 ? Number(vehiculo.cuota_diaria || 1000) : 0;
  }
  if (esDomingo && vehiculo.cuota_domingo != null) return Number(vehiculo.cuota_domingo);
  return Number(vehiculo.cuota_diaria || 0);
}

function obtenerAdeudosVehiculo(v) {
  const adeudos = [];
  const hoyDate = new Date(HOY + 'T12:00:00');
  for (let i = 1; i <= 15; i++) {
    const d = new Date(hoyDate);
    d.setDate(d.getDate() - i);
    const fechaStr = d.toISOString().slice(0, 10);
    const reg = state.pagos.find(p => p.vehiculo_id === v.id && p.fecha === fechaStr);
    if (reg) {
      const falta = Number(reg.cuota_esperada) - Number(reg.monto_pagado);
      if (falta > 0) adeudos.push({ fecha: fechaStr, falta });
    } else {
      const esp = calcularCuotaEsperada(v, fechaStr, 'normal');
      if (esp > 0) adeudos.push({ fecha: fechaStr, falta: esp });
    }
  }
  return adeudos;
}

function generarAlertas() {
  const alertas = [];
  const hoyDate = new Date(HOY + 'T12:00:00');
  const esLunes = hoyDate.getDay() === 1;
  const ultimoDiaMes = new Date(hoyDate.getFullYear(), hoyDate.getMonth() + 1, 0).getDate();

  if (hoyDate.getDate() >= ultimoDiaMes - 1) {
    alertas.push({ nivel: 'alta', titulo: 'Pago de Administración y Piso', detalle: 'Recordatorio fin de mes para pagar administración y piso del mes siguiente.', fecha: HOY });
  }

  state.vehiculos.forEach(v => {
    if (v.grupo === 'trabajo') {
      const chkHoy = state.checklists.find(c => c.vehiculo_id === v.id && c.fecha === HOY);
      if (!chkHoy) {
        alertas.push({ nivel: 'media', titulo: `Checklist pendiente: ${v.unidad}`, detalle: `${v.conductor_nombre || 'Sin conductor'} aún no palomea hoy.`, fecha: HOY, vehiculoId: v.id });
      }
      const cuotaHoy = calcularCuotaEsperada(v, HOY);
      const pagoHoy = state.pagos.find(p => p.vehiculo_id === v.id && p.fecha === HOY);
      if (cuotaHoy > 0 && (!pagoHoy || Number(pagoHoy.monto_pagado) < Number(pagoHoy.cuota_esperada))) {
        alertas.push({ nivel: 'media', titulo: `Cuota pendiente hoy: ${v.unidad}`, detalle: `${v.conductor_nombre || 'Sin asignar'} debe $${cuotaHoy - Number(pagoHoy?.monto_pagado || 0)} hoy.`, fecha: HOY, vehiculoId: v.id });
      }
      const adeudos = obtenerAdeudosVehiculo(v);
      if (adeudos.length >= 2) {
        const totalDeuda = adeudos.reduce((s, a) => s + a.falta, 0);
        alertas.push({ nivel: 'alta', titulo: `ATRASO (+2 días): ${v.unidad}`, detalle: `${v.conductor_nombre || 'Sin asignar'} acumula ${adeudos.length} días pendientes ($${totalDeuda}).`, fecha: adeudos[adeudos.length - 1].fecha, vehiculoId: v.id });
      }
      if (esLunes && adeudos.length) {
        alertas.push({ nivel: 'media', titulo: `Recordatorio Lunes (${v.unidad})`, detalle: `Revisar pendientes del fin de semana de ${v.conductor_nombre || 'conductor'}.`, fecha: HOY, vehiculoId: v.id });
      }
    }
    if (v.en_taller && v.fecha_entrada_taller) {
      const dias = Math.floor((hoyDate - new Date(v.fecha_entrada_taller + 'T12:00:00')) / 86400000);
      if (dias > 7) {
        alertas.push({ nivel: 'alta', titulo: `Taller prolongado (${dias} días): ${v.unidad || v.placas}`, detalle: `Motivo: ${v.motivo_taller || 'No especificado'}.`, fecha: v.fecha_entrada_taller, vehiculoId: v.id });
      }
    }
    const mants = state.mantenimientos.filter(m => m.vehiculo_id === v.id);
    if (mants.length) {
      const diasSinMant = Math.floor((hoyDate - new Date(mants[0].fecha + 'T12:00:00')) / 86400000);
      if (diasSinMant >= 90) {
        alertas.push({ nivel: 'media', titulo: `3 meses sin mantenimiento: ${v.unidad || v.placas}`, detalle: `Último registro hace ${diasSinMant} días.`, fecha: mants[0].fecha, vehiculoId: v.id });
      }
    }
    const ultimoAceite = mants.find(m => m.tipo === 'aceite');
    if (ultimoAceite) {
      const diasAceite = Math.floor((hoyDate - new Date(ultimoAceite.fecha + 'T12:00:00')) / 86400000);
      if (diasAceite >= 180 || (v.odometro_actual - Number(ultimoAceite.km || 0)) >= 10000) {
        alertas.push({ nivel: 'alta', titulo: `Cambio aceite / 10,000 km: ${v.unidad || v.placas}`, detalle: `Odómetro: ${v.odometro_actual} km.`, fecha: ultimoAceite.fecha, vehiculoId: v.id });
      }
    }
    if (v.seguro_vencimiento) {
      const diasSeg = Math.floor((new Date(v.seguro_vencimiento + 'T12:00:00') - hoyDate) / 86400000);
      if (diasSeg <= 30) {
        alertas.push({ nivel: diasSeg <= 15 ? 'alta' : 'media', titulo: diasSeg < 0 ? `SEGURO VENCIDO: ${v.unidad || v.placas}` : `Seguro vence en ${diasSeg} días: ${v.unidad || v.placas}`, detalle: `${v.seguro_compania || ''} • Póliza: ${v.seguro_poliza || ''}`, fecha: v.seguro_vencimiento, vehiculoId: v.id });
      }
    }
    if (v.ultima_verificacion) {
      const meses = v.grupo === 'trabajo' ? 4 : 12;
      const prox = new Date(v.ultima_verificacion + 'T12:00:00');
      prox.setMonth(prox.getMonth() + meses);
      const diasVer = Math.floor((prox - hoyDate) / 86400000);
      if (diasVer <= 30) {
        alertas.push({ nivel: diasVer < 0 ? 'alta' : 'media', titulo: `Verificación ${v.grupo === 'trabajo' ? '(4 meses)' : '(Anual)'}: ${v.unidad || v.placas}`, detalle: `Placas ${v.placas} • Fecha est: ${prox.toISOString().slice(0,10)}`, fecha: prox.toISOString().slice(0,10), vehiculoId: v.id });
      }
    }
  });

  state.personas.forEach(p => {
    [['Licencia', p.vigencia_licencia], ['Gafete', p.vigencia_gafete], ['INE', p.vigencia_ine]].forEach(([doc, fec]) => {
      if (fec) {
        const dias = Math.floor((new Date(fec + 'T12:00:00') - hoyDate) / 86400000);
        if (dias <= 30) {
          alertas.push({ nivel: dias < 0 ? 'alta' : 'media', titulo: `${doc} por vencer: ${p.nombre}`, detalle: `Vence el ${fec}.`, fecha: fec });
        }
      }
    });
  });

  return alertas.sort((a, b) => a.fecha.localeCompare(b.fecha));
}

function exportarCSV(tipo) {
  let rows = [];
  if (tipo === 'pagos') {
    rows = [['Fecha', 'Unidad', 'Conductor', 'Tipo Dia', 'Cuota Esperada', 'Monto Pagado', 'Metodo', 'Notas']];
    state.pagos.forEach(p => {
      const v = state.vehiculos.find(x => x.id === p.vehiculo_id) || {};
      rows.push([p.fecha, v.unidad || v.placas, v.conductor_nombre || '', p.tipo_dia, p.cuota_esperada, p.monto_pagado, p.metodo_pago, (p.notas || '').replace(/,/g, ' ')]);
    });
  } else if (tipo === 'mantenimiento') {
    rows = [['Fecha', 'Unidad', 'Placas', 'KM', 'Tipo', 'Componente', 'Descripcion', 'Refaccion', 'Mano Obra', 'Total']];
    state.mantenimientos.forEach(m => {
      const v = state.vehiculos.find(x => x.id === m.vehiculo_id) || {};
      rows.push([m.fecha, v.unidad || v.placas, v.placas, m.km || '', m.tipo, m.componente || '', (m.descripcion || '').replace(/,/g, ' '), m.costo_refaccion, m.costo_mano_obra, m.costo_total]);
    });
  } else {
    rows = [['Grupo', 'Unidad', 'Vehiculo', 'Placas', 'VIN', 'Conductor', 'Cuota Diaria', 'Odometro', 'Seguro Vence']];
    state.vehiculos.forEach(v => {
      rows.push([v.grupo, v.unidad || '', v.vehiculo.replace(/,/g, ' '), v.placas, v.vin, v.conductor_nombre || '', v.cuota_diaria, v.odometro_actual, v.seguro_vencimiento || '']);
    });
  }
  const csv = rows.map(r => r.join(',')).join('\n');
  const blob = new Blob(['\uFEFF' + csv], { type: 'text/csv;charset=utf-8;' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `PALOMINO_${tipo}_${HOY}.csv`;
  a.click();
}

function loginAs(role) {
  const code = prompt(role === 'admin' ? 'Ingresa tu PIN de Administrador:' : 'Ingresa tu código personal:');
  if (!code) return;
  const clean = code.trim().toUpperCase();

  if (role === 'admin') {
    const isMainAdmin = clean === String(state.config.pin_admin).toUpperCase();
    const extraAdmin = state.personas.find(p => p.rol === 'admin_adicional' && p.codigo_acceso.toUpperCase() === clean);
    if (isMainAdmin || extraAdmin) {
      state.session = { role: 'admin', user: extraAdmin || { nombre: state.config.nombre_admin } };
      state.tab = 'inicio';
      document.body.classList.remove('conductor-mode');
      render();
    } else {
      const esConductor = state.personas.find(p => p.codigo_acceso.toUpperCase() === clean);
      if (esConductor) {
        alert(`Ese código pertenece a ${esConductor.nombre}. Entra por el botón "${esConductor.rol === 'conductor_trabajo' ? 'Conductor transporte' : 'Conductor particular'}".`);
      } else {
        alert('PIN incorrecto.');
      }
    }
    return;
  }

  const persona = state.personas.find(p => p.codigo_acceso.toUpperCase() === clean);
  if (!persona) {
    alert('Código no encontrado. Verifica con Quique.');
    return;
  }
  if (role === 'transporte' && persona.rol !== 'conductor_trabajo') {
    alert(`Aviso: ${persona.nombre} está registrado como Particular/Propietario. Usa el botón "Conductor particular".`);
    return;
  }
  if (role === 'particular' && persona.rol === 'conductor_trabajo') {
    alert(`Aviso: ${persona.nombre} es conductor de unidad de trabajo. Usa el botón "Conductor transporte".`);
    return;
  }

  state.session = { role, user: persona };
  state.tab = 'mi_unidad';
  document.body.classList.add('conductor-mode');
  render();
}

function logout() {
  state.session = null;
  document.body.classList.remove('conductor-mode');
  render();
}

function el(tag, attrs = {}, children = []) {
  const node = document.createElement(tag);
  Object.entries(attrs).forEach(([k, v]) => {
    if (k === 'class') node.className = v;
    else if (k.startsWith('on') && typeof v === 'function') node.addEventListener(k.slice(2).toLowerCase(), v);
    else if (v !== null && v !== undefined) node.setAttribute(k, v);
  });
  (Array.isArray(children) ? children : [children]).forEach(c => {
    if (c === null || c === undefined) return;
    node.appendChild(typeof c === 'string' || typeof c === 'number' ? document.createTextNode(String(c)) : c);
  });
  return node;
}

function renderLoginNode() {
  return el('div', { class: 'min-h-screen bg-[#0c2340] flex flex-col items-center justify-center p-6 text-white' }, [
    el('img', { src: '/icon.png', alt: 'PALOMINO', class: 'w-28 h-28 rounded-3xl shadow-2xl mb-4 border-2 border-amber-600/40' }),
    el('h1', { class: 'text-2xl font-extrabold tracking-wide' }, 'PALOMINO'),
    el('p', { class: 'text-slate-300 text-sm mb-8' }, 'Pagos y Camionetas • Aguascalientes'),
    el('div', { class: 'w-full max-w-sm space-y-4' }, [
      el('button', { onclick: () => loginAs('admin'), class: 'w-full py-4 px-5 bg-amber-600 hover:bg-amber-500 active:scale-95 transition rounded-2xl font-bold text-lg shadow-lg' }, 'Administrador'),
      el('button', { onclick: () => loginAs('transporte'), class: 'w-full py-4 px-5 bg-white text-[#0c2340] hover:bg-slate-100 active:scale-95 transition rounded-2xl font-bold text-lg shadow-lg' }, 'Conductor transporte'),
      el('button', { onclick: () => loginAs('particular'), class: 'w-full py-4 px-5 bg-slate-800 border border-slate-600 hover:bg-slate-700 active:scale-95 transition rounded-2xl font-bold text-lg shadow-lg' }, 'Conductor particular')
    ]),
    el('p', { class: 'text-xs text-slate-400 mt-10' }, 'PIN inicial Admin: 1234 (editable adentro)')
  ]);
}

async function guardarPago(e) {
  e.preventDefault();
  const fd = new FormData(e.target);
  const vehiculoId = fd.get('vehiculo_id');
  const fecha = fd.get('fecha');
  const tipoDia = fd.get('tipo_dia');
  const monto = Number(fd.get('monto_pagado') || 0);
  const metodo = fd.get('metodo_pago');
  const file = fd.get('comprobante');
  if ((metodo === 'transferencia' || metodo === 'deposito') && (!file || !file.size)) {
    alert('Foto de comprobante obligatoria para transferencia o depósito.');
    return;
  }
  const v = state.vehiculos.find(x => x.id === vehiculoId);
  const cuotaEsp = calcularCuotaEsperada(v, fecha, tipoDia);
  const url = await uploadFile(file, 'pagos');
  const payload = {
    vehiculo_id: vehiculoId,
    conductor_id: v?.conductor_id || null,
    fecha,
    tipo_dia: tipoDia,
    cuota_esperada: cuotaEsp,
    monto_pagado: monto,
    metodo_pago: cuotaEsp === 0 && monto === 0 ? 'sin_cuota' : metodo,
    notas: fd.get('notas') || ''
  };
  if (url) payload.comprobante_url = url;
  const { error } = await db.from('pagos_cuotas').upsert(payload, { onConflict: 'vehiculo_id,fecha' });
  if (error) return alert('Error: ' + error.message);
  await loadAllData();
}

async function guardarChecklist(e, vehiculoId, conductorId) {
  e.preventDefault();
  const fd = new FormData(e.target);
  const fotoUrl = await uploadFile(fd.get('foto_gas'), 'checklists');
  const payload = {
    vehiculo_id: vehiculoId,
    conductor_id: conductorId,
    fecha: HOY,
    llantas: !!fd.get('llantas'),
    luces: !!fd.get('luces'),
    frenos: !!fd.get('frenos'),
    anticongelante: !!fd.get('anticongelante'),
    aceite: !!fd.get('aceite'),
    liquido_frenos: !!fd.get('liquido_frenos'),
    limpiaparabrisas: !!fd.get('limpiaparabrisas'),
    fundas_asientos: !!fd.get('fundas_asientos'),
    cabeceras: !!fd.get('cabeceras'),
    foto_gasolina_url: fotoUrl
  };
  const { error } = await db.from('checklists').upsert(payload, { onConflict: 'vehiculo_id,fecha' });
  if (error) return alert('Error: ' + error.message);
  await loadAllData();
}

async function guardarMantenimiento(e, vehiculoId, autor) {
  e.preventDefault();
  const fd = new FormData(e.target);
  const km = Number(fd.get('km') || 0);
  const fotoUrl = await uploadFile(fd.get('foto'), 'mantenimiento');
  const payload = {
    vehiculo_id: vehiculoId,
    fecha: fd.get('fecha') || HOY,
    km: km || null,
    tipo: fd.get('tipo'),
    componente: fd.get('componente') || '',
    descripcion: fd.get('descripcion'),
    costo_refaccion: Number(fd.get('costo_refaccion') || 0),
    costo_mano_obra: Number(fd.get('costo_mano_obra') || 0),
    foto_url: fotoUrl,
    registrado_por: autor
  };
  const { error } = await db.from('mantenimientos').insert(payload);
  if (error) return alert('Error: ' + error.message);
  if (km > 0) await db.from('vehiculos').update({ odometro_actual: km }).eq('id', vehiculoId);
  await loadAllData();
}

function renderConductorNode() {
  const user = state.session.user;
  const esTrabajo = state.session.role === 'transporte';
  const v = state.vehiculos.find(x => x.conductor_id === user.id || x.conductor_nombre === user.nombre);
  const alertas = generarAlertas().filter(a => !a.vehiculoId || (v && a.vehiculoId === v.id));
  const misPagos = v ? state.pagos.filter(p => p.vehiculo_id === v.id) : [];
  const misPrestamos = state.prestamos.filter(pr => pr.conductor_id === user.id);
  const saldoPrestamo = misPrestamos.reduce((s, pr) => s + (pr.tipo === 'prestamo' ? Number(pr.monto) : -Number(pr.monto)), 0);
  const misMants = v ? state.mantenimientos.filter(m => m.vehiculo_id === v.id) : [];
  const chkHoy = v ? state.checklists.find(c => c.vehiculo_id === v.id && c.fecha === HOY) : null;

  return el('div', { class: 'no-select pb-20 max-w-lg mx-auto', oncontextmenu: e => e.preventDefault() }, [
    el('div', { class: 'watermark no-select' }, Array(10).fill(`${user.nombre} • CONFIDENCIAL`).map(t => el('span', {}, t))),
    el('header', { class: 'bg-[#0c2340] text-white p-4 flex justify-between items-center sticky top-0 z-30 shadow' }, [
      el('div', {}, [
        el('p', { class: 'text-xs text-amber-400 font-semibold' }, esTrabajo ? 'CONDUCTOR TRANSPORTE' : 'CONDUCTOR PARTICULAR'),
        el('h2', { class: 'font-bold text-base' }, user.nombre)
      ]),
      el('button', { onclick: logout, class: 'text-xs bg-slate-800 px-3 py-1.5 rounded-lg border border-slate-600' }, 'Salir')
    ]),
    !v ? el('div', { class: 'p-4' }, el('div', { class: 'bg-white p-4 rounded-xl shadow text-sm' }, 'No tienes vehículo asignado aún.')) :
    el('div', { class: 'p-4 space-y-4' }, [
      el('div', { class: 'bg-white p-4 rounded-2xl shadow border-l-4 border-amber-600' }, [
        el('span', { class: 'text-xs font-bold px-2 py-0.5 rounded bg-slate-100' }, v.unidad || 'Particular'),
        el('h3', { class: 'font-bold text-lg mt-1' }, v.vehiculo),
        el('p', { class: 'text-sm text-slate-600' }, `Placas: ${v.placas} • Odómetro: ${v.odometro_actual || 0} km`)
      ]),
      alertas.length ? el('div', { class: 'bg-red-50 border border-red-200 p-3 rounded-xl space-y-1' }, [
        el('p', { class: 'text-xs font-bold text-red-700' }, `ALERTAS PENDIENTES (${alertas.length})`),
        ...alertas.slice(0, 5).map(a => el('p', { class: 'text-xs text-red-800' }, `• ${a.titulo}: ${a.detalle}`))
      ]) : null,
      esTrabajo ? el('div', { class: 'bg-white p-4 rounded-2xl shadow' }, [
        el('h4', { class: 'font-bold text-sm mb-2' }, `Checklist Diario (${HOY})`),
        chkHoy ? el('p', { class: 'text-xs text-emerald-700 font-semibold' }, '✓ Checklist completado hoy.') :
        el('form', { onsubmit: e => guardarChecklist(e, v.id, user.id), class: 'space-y-2 text-xs' }, [
          el('div', { class: 'grid grid-cols-2 gap-2' }, [
            ['llantas','Llantas'],['luces','Luces'],['frenos','Frenos'],['anticongelante','Anticongelante'],
            ['aceite','Aceite'],['liquido_frenos','Líq. Frenos'],['limpiaparabrisas','Limpiaparabrisas'],
            ['fundas_asientos','Fundas asientos'],['cabeceras','Cabeceras']
          ].map(([k, lbl]) => el('label', { class: 'flex items-center gap-2 bg-slate-50 p-2 rounded border' }, [
            el('input', { type: 'checkbox', name: k, class: 'w-4 h-4' }), el('span', {}, lbl)
          ]))),
          el('input', { type: 'file', name: 'foto_gas', accept: 'image/*', class: 'text-xs w-full' }),
          el('button', { type: 'submit', class: 'w-full py-2.5 bg-[#0c2340] text-white font-bold rounded-xl' }, 'Guardar Checklist')
        ])
      ]) : null,
      esTrabajo ? el('div', { class: 'bg-white p-4 rounded-2xl shadow' }, [
        el('h4', { class: 'font-bold text-sm mb-1' }, 'Mis Cuotas y Préstamos'),
        el('p', { class: 'text-xs text-slate-600 mb-2' }, `Saldo préstamos: $${saldoPrestamo}`),
        el('div', { class: 'max-h-40 overflow-y-auto divide-y text-xs' }, misPagos.slice(0, 15).map(p =>
          el('div', { class: 'py-2 flex justify-between' }, [
            el('span', {}, `${p.fecha} (${p.tipo_dia})`),
            el('span', { class: Number(p.monto_pagado) >= Number(p.cuota_esperada) ? 'text-emerald-700 font-bold' : 'text-red-600 font-bold' }, `$${p.monto_pagado} / $${p.cuota_esperada}`)
          ])
        ))
      ]) : null,
      el('div', { class: 'bg-white p-4 rounded-2xl shadow' }, [
        el('h4', { class: 'font-bold text-sm mb-2' }, 'Mantenimiento y Reparaciones'),
        el('form', { onsubmit: e => guardarMantenimiento(e, v.id, user.nombre), class: 'space-y-2 text-xs mb-3 bg-slate-50 p-2.5 rounded-xl border' }, [
          el('select', { name: 'tipo', class: 'w-full p-2 border rounded bg-white' }, [
            el('option', { value: 'preventivo' }, 'Preventivo'),
            el('option', { value: 'correctivo' }, 'Correctivo'),
            el('option', { value: 'correctivo_urgente' }, '¡Correctivo Urgente!'),
            el('option', { value: 'lectura_km' }, 'Lectura Odómetro KM')
          ]),
          el('div', { class: 'grid grid-cols-2 gap-2' }, [
            el('input', { type: 'number', name: 'km', placeholder: 'KM actuales', class: 'p-2 border rounded bg-white' }),
            el('input', { type: 'number', name: 'costo_refaccion', placeholder: 'Costo $', class: 'p-2 border rounded bg-white' })
          ]),
          el('input', { type: 'text', name: 'descripcion', required: 'true', placeholder: 'Descripción o pieza...', class: 'w-full p-2 border rounded bg-white' }),
          el('button', { type: 'submit', class: 'w-full py-2 bg-amber-600 text-white font-bold rounded-lg' }, 'Registrar')
        ]),
        el('div', { class: 'max-h-40 overflow-y-auto divide-y text-xs' }, misMants.map(m =>
          el('div', { class: 'py-2' }, [
            el('div', { class: 'font-bold' }, `${m.fecha} • ${m.tipo.toUpperCase()} (${m.km || 0} km)`),
            el('p', { class: 'text-slate-600' }, m.descripcion)
          ])
        ))
      ])
    ])
  ]);
}

function renderAdminNode() {
  const alertas = generarAlertas();
  const trabajo = state.vehiculos.filter(v => v.grupo === 'trabajo');
  const particulares = state.vehiculos.filter(v => v.grupo === 'particular');
  const cobradoHoy = state.pagos.filter(p => p.fecha === HOY).reduce((s, p) => s + Number(p.monto_pagado), 0);
  const tabs = [
    ['inicio', 'Inicio'], ['pagos', 'Cuotas'], ['flotilla', `Unidades (${state.vehiculos.length})`],
    ['personas', `Personas (${state.personas.length})`], ['taller', 'Taller/KM'], ['expediente', 'Expediente'], ['informes', 'Informes']
  ];
  const body = el('div', { class: 'p-4 space-y-4 max-w-2xl mx-auto' });

  if (state.tab === 'inicio') {
    body.appendChild(el('div', { class: 'grid grid-cols-2 gap-3' }, [
      el('div', { class: 'bg-white p-4 rounded-2xl shadow border-l-4 border-emerald-600' }, [
        el('p', { class: 'text-xs text-slate-500' }, `Cobrado Hoy (${HOY})`),
        el('p', { class: 'text-2xl font-extrabold text-emerald-700' }, `$${cobradoHoy.toLocaleString()}`)
      ]),
      el('div', { class: 'bg-white p-4 rounded-2xl shadow border-l-4 border-red-600' }, [
        el('p', { class: 'text-xs text-slate-500' }, 'Alertas Activas'),
        el('p', { class: 'text-2xl font-extrabold text-red-600' }, String(alertas.length))
      ])
    ]));
    body.appendChild(el('div', { class: 'bg-white p-4 rounded-2xl shadow' }, [
      el('h3', { class: 'font-bold text-sm mb-2' }, 'Quién Pagó Hoy (Unidades de Trabajo)'),
      el('div', { class: 'divide-y text-xs' }, trabajo.map(v => {
        const esp = calcularCuotaEsperada(v, HOY);
        const pag = state.pagos.find(p => p.vehiculo_id === v.id && p.fecha === HOY);
        const pagado = Number(pag?.monto_pagado || 0);
        const ok = pagado >= esp;
        const conductor = state.personas.find(p => p.id === v.conductor_id || p.nombre === v.conductor_nombre);
        const tel = (conductor?.telefono || '').replace(/\D/g, '');
        const waNum = tel ? (tel.length === 10 ? `52${tel}` : tel) : '';
        const msg = encodeURIComponent(`Hola ${v.conductor_nombre || ''}, recordatorio de cuota pendiente de la unidad ${v.unidad} por $${esp - pagado}.`);

        return el('div', { class: 'py-2.5 flex justify-between items-center' }, [
          el('div', {}, [
            el('p', { class: 'font-bold' }, `${v.unidad} • ${v.conductor_nombre || 'Sin asignar'}`),
            el('p', { class: 'text-slate-500' }, `Cuota hoy: $${esp} • Pagado: $${pagado}`)
          ]),
          ok ? el('span', { class: 'px-2.5 py-1 bg-emerald-100 text-emerald-800 rounded-full font-bold' }, 'Al corriente') :
          el('a', {
            href: `https://wa.me/${waNum}?text=${msg}`,
            target: '_blank',
            rel: 'noopener noreferrer',
            class: 'px-2.5 py-1 bg-amber-600 text-white rounded-full font-bold'
          }, 'WhatsApp')
        ]);
      }))
    ]));
    body.appendChild(el('div', { class: 'bg-white p-4 rounded-2xl shadow space-y-2' }, [
      el('h3', { class: 'font-bold text-sm' }, `Panel Único de Alertas (${alertas.length})`),
      ...alertas.map(a => el('div', { class: `p-2.5 rounded-xl border text-xs ${a.nivel === 'alta' ? 'bg-red-50 border-red-200 text-red-900' : 'bg-amber-50 border-amber-200 text-amber-900'}` }, [
        el('p', { class: 'font-bold' }, `${a.titulo} (${a.fecha})`),
        el('p', {}, a.detalle)
      ]))
    ]));
  }

  if (state.tab === 'pagos') {
    body.appendChild(el('form', { onsubmit: guardarPago, class: 'bg-white p-4 rounded-2xl shadow space-y-3 text-xs' }, [
      el('h3', { class: 'font-bold text-sm' }, 'Registrar Pago / Troncal / Descanso'),
      el('select', { name: 'vehiculo_id', class: 'w-full p-2.5 border rounded-xl bg-white' }, trabajo.map(v => el('option', { value: v.id }, `${v.unidad} - ${v.conductor_nombre || 'Sin asignar'} ($${v.cuota_diaria})`))),
      el('div', { class: 'grid grid-cols-2 gap-2' }, [
        el('input', { type: 'date', name: 'fecha', value: HOY, required: 'true', class: 'p-2.5 border rounded-xl' }),
        el('select', { name: 'tipo_dia', class: 'p-2.5 border rounded-xl bg-white' }, [
          el('option', { value: 'normal' }, 'Día Normal'),
          el('option', { value: 'troncal' }, 'Día de Troncal'),
          el('option', { value: 'domingo' }, 'Domingo'),
          el('option', { value: 'descanso' }, 'Descanso ($0)'),
          el('option', { value: 'taller' }, 'En Taller ($0)')
        ])
      ]),
      el('div', { class: 'grid grid-cols-2 gap-2' }, [
        el('input', { type: 'number', name: 'monto_pagado', placeholder: 'Monto pagado $', required: 'true', class: 'p-2.5 border rounded-xl' }),
        el('select', { name: 'metodo_pago', class: 'p-2.5 border rounded-xl bg-white' }, [
          el('option', { value: 'efectivo' }, 'Efectivo'),
          el('option', { value: 'transferencia' }, 'Transferencia (Foto oblig.)'),
          el('option', { value: 'deposito' }, 'Depósito (Foto oblig.)')
        ])
      ]),
      el('input', { type: 'file', name: 'comprobante', accept: 'image/*', class: 'w-full' }),
      el('input', { type: 'text', name: 'notas', placeholder: 'Notas opcionales...', class: 'w-full p-2.5 border rounded-xl' }),
      el('button', { type: 'submit', class: 'w-full py-3 bg-[#0c2340] text-white font-bold rounded-xl' }, 'Guardar Registro de Cuota')
    ]));

    body.appendChild(el('div', { class: 'bg-white p-4 rounded-2xl shadow' }, [
      el('h3', { class: 'font-bold text-sm mb-2' }, 'Historial Reciente de Cuotas'),
      el('div', { class: 'divide-y text-xs max-h-72 overflow-y-auto' }, state.pagos.slice(0, 30).map(p => {
        const v = state.vehiculos.find(x => x.id === p.vehiculo_id) || {};
        return el('div', { class: 'py-2 flex justify-between items-center' }, [
          el('div', {}, [
            el('p', { class: 'font-bold' }, `${v.unidad || ''} • ${p.fecha} (${p.tipo_dia})`),
            el('p', { class: 'text-slate-500' }, `${v.conductor_nombre || ''} • ${p.metodo_pago}`)
          ]),
          el('div', { class: 'text-right' }, [
            el('p', { class: Number(p.monto_pagado) >= Number(p.cuota_esperada) ? 'text-emerald-700 font-bold' : 'text-red-600 font-bold' }, `$${p.monto_pagado} / $${p.cuota_esperada}`),
            p.comprobante_url ? el('a', { href: p.comprobante_url, target: '_blank', class: 'text-blue-600 underline' }, 'Ver foto') : null
          ])
        ]);
      }))
    ]));
  }

  if (state.tab === 'flotilla') {
    body.appendChild(el('input', {
      type: 'text', value: state.searchQuery, placeholder: 'Buscar por placa, VIN, unidad o conductor...',
      oninput: e => { state.searchQuery = e.target.value.toLowerCase(); render(); },
      class: 'w-full p-3 bg-white border rounded-xl shadow-sm text-xs'
    }));
    const filtrados = state.vehiculos.filter(v =>
      `${v.unidad} ${v.vehiculo} ${v.placas} ${v.vin} ${v.conductor_nombre}`.toLowerCase().includes(state.searchQuery)
    );
    body.appendChild(el('div', { class: 'space-y-3' }, filtrados.map(v =>
      el('div', { class: 'bg-white p-4 rounded-2xl shadow text-xs space-y-1.5 border-l-4 ' + (v.grupo === 'trabajo' ? 'border-amber-600' : 'border-slate-400') }, [
        el('div', { class: 'flex justify-between font-bold text-sm' }, [
          el('span', {}, `${v.unidad || 'Part.'} • ${v.vehiculo}`),
          el('span', { class: 'text-amber-700' }, v.placas)
        ]),
        el('p', {}, `VIN: ${v.vin} • Motor: ${v.motor || 'N/D'}`),
        el('p', {}, `Propietario: ${v.propietario} (${v.rfc_propietario || 'Sin RFC'})`),
        el('p', {}, `Conductor: ${v.conductor_nombre || 'Por asignar'} • Odómetro: ${v.odometro_actual} km`),
        v.grupo === 'trabajo' ? el('p', { class: 'text-emerald-700 font-semibold' }, `Ruta: ${v.ruta} • ${v.regla_especial || ''}`) : null,
        el('p', { class: 'text-slate-500' }, `Tarjeta vigente: ${v.vigencia_tarjeta || 'N/D'} • Últ. Verificación: ${v.ultima_verificacion || 'N/D'}`)
      ])
    )));
  }

  if (state.tab === 'expediente') {
    body.appendChild(el('div', { class: 'bg-white p-4 rounded-2xl shadow space-y-3 text-xs' }, [
      el('h3', { class: 'font-bold text-sm' }, `Expediente Digital (${state.expedientes.length} documentos)`),
      !state.expedientes.length
        ? el('p', { class: 'text-slate-500' }, 'Aún no hay documentos cargados en la tabla expediente_documentos.')
        : el('div', { class: 'divide-y' }, state.expedientes.map(doc => {
            const v = state.vehiculos.find(x => x.id === doc.vehiculo_id);
            const p = state.personas.find(x => x.id === doc.persona_id);
            return el('div', { class: 'py-2.5 flex justify-between items-center' }, [
              el('div', {}, [
                el('p', { class: 'font-bold' }, doc.tipo_documento || doc.titulo || 'Documento'),
                el('p', { class: 'text-slate-500' }, `${v ? (v.unidad || v.placas) : (p ? p.nombre : 'General')} • ${doc.fecha_documento || ''}`)
              ]),
              doc.archivo_url
                ? el('a', { href: doc.archivo_url, target: '_blank', class: 'px-3 py-1.5 bg-[#0c2340] text-white rounded-lg font-bold' }, 'Abrir')
                : el('span', { class: 'text-slate-400' }, 'Sin archivo')
            ]);
          }))
    ]));
  }

  if (state.tab === 'personas') {
    body.appendChild(el('div', { class: 'bg-white p-4 rounded-2xl shadow divide-y text-xs' }, state.personas.map(p =>
      el('div', { class: 'py-2.5 flex justify-between items-center' }, [
        el('div', {}, [
          el('p', { class: 'font-bold text-sm' }, p.nombre),
          el('p', { class: 'text-slate-500' }, `Rol: ${p.rol} • Código acceso: ${p.codigo_acceso}`)
        ]),
        el('button', {
          onclick: async () => {
            const nuevo = prompt(`Nuevo código/PIN para ${p.nombre}:`, p.codigo_acceso);
            if (nuevo) { await db.from('personas').update({ codigo_acceso: nuevo.trim().toUpperCase() }).eq('id', p.id); loadAllData(); }
          },
          class: 'px-2.5 py-1 bg-slate-100 rounded-lg font-bold'
        }, 'Cambiar código')
      ])
    )));
  }

  if (state.tab === 'taller') {
    body.appendChild(el('form', { onsubmit: e => guardarMantenimiento(e, e.target.vehiculo_id.value, state.session.user.nombre), class: 'bg-white p-4 rounded-2xl shadow space-y-2.5 text-xs' }, [
      el('h3', { class: 'font-bold text-sm' }, 'Registrar Mantenimiento / Lectura KM Zeek'),
      el('select', { name: 'vehiculo_id', class: 'w-full p-2.5 border rounded-xl bg-white' }, state.vehiculos.map(v => el('option', { value: v.id }, `${v.unidad || v.placas} - ${v.vehiculo}`))),
      el('div', { class: 'grid grid-cols-2 gap-2' }, [
        el('select', { name: 'tipo', class: 'p-2.5 border rounded-xl bg-white' }, [
          el('option', { value: 'preventivo' }, 'Preventivo'),
          el('option', { value: 'correctivo' }, 'Correctivo'),
          el('option', { value: 'aceite' }, 'Cambio de Aceite'),
          el('option', { value: 'llantas' }, 'Llantas / Alineación'),
          el('option', { value: 'revision_sistema' }, 'Revisión Sistema'),
          el('option', { value: 'lectura_km' }, 'Lectura KM GPS')
        ]),
        el('input', { type: 'number', name: 'km', placeholder: 'Kilometraje actual', class: 'p-2.5 border rounded-xl' })
      ]),
      el('input', { type: 'text', name: 'componente', placeholder: 'Componente (bujías, clutch, amortiguadores, batería...)', class: 'w-full p-2.5 border rounded-xl' }),
      el('input', { type: 'text', name: 'descripcion', required: 'true', placeholder: 'Detalle del servicio o lectura...', class: 'w-full p-2.5 border rounded-xl' }),
      el('div', { class: 'grid grid-cols-2 gap-2' }, [
        el('input', { type: 'number', name: 'costo_refaccion', placeholder: 'Costo refacción $', class: 'p-2.5 border rounded-xl' }),
        el('input', { type: 'number', name: 'costo_mano_obra', placeholder: 'Mano de obra $', class: 'p-2.5 border rounded-xl' })
      ]),
      el('button', { type: 'submit', class: 'w-full py-3 bg-amber-600 text-white font-bold rounded-xl' }, 'Guardar Registro')
    ]));
  }

  if (state.tab === 'informes') {
    body.appendChild(el('div', { class: 'bg-white p-4 rounded-2xl shadow space-y-3 text-xs' }, [
      el('h3', { class: 'font-bold text-sm' }, 'Descargar Informes en CSV y Configuración'),
      el('div', { class: 'grid grid-cols-1 gap-2' }, [
        el('button', { onclick: () => exportarCSV('pagos'), class: 'py-3 bg-emerald-700 text-white font-bold rounded-xl' }, 'Descargar CSV de Cuotas y Pagos'),
        el('button', { onclick: () => exportarCSV('mantenimiento'), class: 'py-3 bg-[#0c2340] text-white font-bold rounded-xl' }, 'Descargar CSV de Mantenimientos y KM'),
        el('button', { onclick: () => exportarCSV('flotilla'), class: 'py-3 bg-slate-700 text-white font-bold rounded-xl' }, 'Descargar CSV de Flotilla Completa')
      ]),
      el('button', {
        onclick: async () => {
          const pin = prompt('Nuevo PIN de Administrador Principal:', state.config.pin_admin);
          if (pin) { await db.from('config_app').update({ pin_admin: pin.trim() }).eq('id', 1); loadAllData(); }
        },
        class: 'w-full py-2.5 border border-slate-300 rounded-xl font-bold mt-4'
      }, 'Cambiar PIN de Administrador')
    ]));
  }

  return el('div', { class: 'pb-20' }, [
    el('header', { class: 'bg-[#0c2340] text-white p-4 sticky top-0 z-30 shadow' }, [
      el('div', { class: 'flex justify-between items-center max-w-2xl mx-auto mb-3' }, [
        el('div', { class: 'flex items-center gap-2.5' }, [
          el('img', { src: '/icon.png', class: 'w-8 h-8 rounded-lg' }),
          el('div', {}, [
            el('h1', { class: 'font-extrabold text-sm leading-tight' }, 'PALOMINO • ADMIN'),
            el('p', { class: 'text-[11px] text-amber-400' }, `${trabajo.length} trabajo • ${particulares.length} particulares`)
          ])
        ]),
        el('button', { onclick: logout, class: 'text-xs bg-slate-800 px-3 py-1.5 rounded-lg border border-slate-600' }, 'Salir')
      ]),
      el('nav', { class: 'flex gap-1.5 overflow-x-auto max-w-2xl mx-auto pb-1' }, tabs.map(([id, lbl]) =>
        el('button', {
          onclick: () => { state.tab = id; render(); },
          class: `px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap ${state.tab === id ? 'bg-amber-600 text-white' : 'bg-slate-800 text-slate-300'}`
        }, lbl)
      ))
    ]),
    body
  ]);
}

function render() {
  const root = document.getElementById('app');
  root.innerHTML = '';
  if (state.loading) {
    root.appendChild(el('div', { class: 'min-h-screen flex items-center justify-center bg-[#0c2340] text-white font-bold' }, 'Cargando PALOMINO...'));
    return;
  }
  if (!state.session) root.appendChild(renderLoginNode());
  else if (state.session.role === 'admin') root.appendChild(renderAdminNode());
  else root.appendChild(renderConductorNode());
}

loadAllData();
