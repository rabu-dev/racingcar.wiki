<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">🚗 Sistema de Vehículos - Documentación</h2>
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📋 Índice</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#descripci%C3%B3n-general">Descripción General</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#controles">Controles</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#sistema-de-marchas">Sistema de Marchas</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#configuraci%C3%B3n">Configuración</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#instalaci%C3%B3n">Instalación</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#caracter%C3%ADsticas-t%C3%A9cnicas">Características Técnicas</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#resoluci%C3%B3n-de-problemas">Resolución de Problemas</a></li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🎮 Descripción General</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Sistema completo de conducción de vehículos para Godot 4 que incluye:</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">✅ Física realista con <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">VehicleBody3D</code></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">⚙️ Sistema de marchas manual (R, N, 1-6)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">🎯 Control de dirección suave con soporte para mando</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">📊 Interfaz de velocidad y marcha actual</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">🔧 Parámetros configurables desde el editor</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🕹️ Controles</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Teclado</h4>
<div class="overflow-x-auto w-full px-2 mb-6">
Tecla | Acción
-- | --
W | Acelerar
S | Frenar
A | Girar izquierda
D | Girar derecha
Q | Bajar marcha
E | Subir marcha

</div>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">4. Interfaz de Usuario</h4>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Crea una escena UI con:</p>
<div role="group" aria-label="Código" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>CanvasLayer
</span></span><span>├── Label (Nombre: display_velocidad)
</span><span>│   └── Texto: "0 km/h"
</span><span>└── Label (Nombre: gear_text)
</span><span>    └── Texto: "1"</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Asigna estos Labels a las propiedades exportadas del script.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🔬 Características Técnicas</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Detección Automática de Ruedas</h4>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El script busca automáticamente todas las ruedas con <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">use_as_steering</code> activado:</p>
<div role="group" aria-label="Código gdscript" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">gdscript</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-gdscript" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(204, 123, 244);">for</span><span> hijo </span><span class="token token" style="color: rgb(204, 123, 244);">in</span><span> </span><span class="token token" style="color: rgb(112, 184, 255);">get_children</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span class="token token" style="color: rgb(211, 215, 222);">)</span><span class="token token" style="color: rgb(211, 215, 222);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(204, 123, 244);">if</span><span> hijo </span><span class="token token" style="color: rgb(204, 123, 244);">is</span><span> VehicleWheel3D</span><span class="token token" style="color: rgb(211, 215, 222);">:</span><span>
</span></span><span><span>        </span><span class="token token" style="color: rgb(204, 123, 244);">if</span><span> hijo</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span>use_as_steering</span><span class="token token" style="color: rgb(211, 215, 222);">:</span><span>
</span></span><span><span>            ruedas_direccion</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span class="token token" style="color: rgb(112, 184, 255);">append</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span>hijo</span><span class="token token" style="color: rgb(211, 215, 222);">)</span></span></code></pre></div></div>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Sistema de Interpolación de Dirección</h4>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El giro se suaviza usando <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">lerp</code> para evitar cambios bruscos:</p>
<div role="group" aria-label="Código gdscript" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">gdscript</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-gdscript" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span>rueda</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span>steering </span><span class="token token" style="color: rgb(234, 236, 240);">=</span><span> </span><span class="token token" style="color: rgb(112, 184, 255);">lerp</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span>rueda</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span>steering</span><span class="token token" style="color: rgb(211, 215, 222);">,</span><span> target_giro</span><span class="token token" style="color: rgb(211, 215, 222);">,</span><span> delta </span><span class="token token" style="color: rgb(234, 236, 240);">*</span><span> </span><span class="token token" style="color: rgb(94, 237, 237);">10.0</span><span class="token token" style="color: rgb(211, 215, 222);">)</span></span></code></pre></div></div>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Control de Potencia Progresivo</h4>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Al superar el límite de velocidad de una marcha:</p>
<div role="group" aria-label="Código gdscript" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">gdscript</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-gdscript" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(204, 123, 244);">var</span><span> exceso </span><span class="token token" style="color: rgb(234, 236, 240);">=</span><span> velocidad_kmh </span><span class="token token" style="color: rgb(234, 236, 240);">-</span><span> limite_marcha
</span></span><span><span>factor_potencia </span><span class="token token" style="color: rgb(234, 236, 240);">=</span><span> </span><span class="token token" style="color: rgb(112, 184, 255);">clamp</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span class="token token" style="color: rgb(94, 237, 237);">1.0</span><span> </span><span class="token token" style="color: rgb(234, 236, 240);">-</span><span> </span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span>exceso </span><span class="token token" style="color: rgb(234, 236, 240);">/</span><span> </span><span class="token token" style="color: rgb(94, 237, 237);">40.0</span><span class="token token" style="color: rgb(211, 215, 222);">)</span><span class="token token" style="color: rgb(211, 215, 222);">,</span><span> </span><span class="token token" style="color: rgb(94, 237, 237);">0.1</span><span class="token token" style="color: rgb(211, 215, 222);">,</span><span> </span><span class="token token" style="color: rgb(94, 237, 237);">1.0</span><span class="token token" style="color: rgb(211, 215, 222);">)</span></span></code></pre></div></div>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Cálculo de Velocidad</h4>
<div role="group" aria-label="Código gdscript" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">gdscript</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-gdscript" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(204, 123, 244);">var</span><span> velocidad_kmh </span><span class="token token" style="color: rgb(234, 236, 240);">=</span><span> linear_velocity</span><span class="token token" style="color: rgb(211, 215, 222);">.</span><span class="token token" style="color: rgb(112, 184, 255);">length</span><span class="token token" style="color: rgb(211, 215, 222);">(</span><span class="token token" style="color: rgb(211, 215, 222);">)</span><span> </span><span class="token token" style="color: rgb(234, 236, 240);">*</span><span> </span><span class="token token" style="color: rgb(94, 237, 237);">3.6</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Convierte la velocidad lineal (m/s) a km/h.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🛠️ Resolución de Problemas</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">❌ "ERROR: No hay ruedas con 'Use As Steering'"</h4>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Solución:</strong> Marca la casilla "Use As Steering" en las ruedas delanteras del vehículo.</p>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">❌ El vehículo no gira</h4>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Causas:</strong></p>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Ruedas no marcadas como direccionales</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">angulo_giro_max</code> demasiado bajo</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Fricción de las ruedas muy alta</li>
</ol>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">❌ El coche se voltea fácilmente</h4>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Soluciones:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Aumenta la masa del <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">VehicleBody3D</code></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Baja el centro de masa añadiendo un <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Node3D</code> como hijo y ajustando <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">center_of_mass_mode</code></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Reduce <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">suspension_travel</code> en las ruedas</li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">❌ Aceleración muy lenta</h4>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Soluciones:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Aumenta <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">fuerza_motor</code></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Reduce la masa del vehículo</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Ajusta los valores de <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">POTENCIA_MARCHAS</code></li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">❌ El mando no responde</h4>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Solución:</strong> Verifica que las acciones estén mapeadas correctamente en el Input Map con los botones/ejes del gamepad.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📊 Diagramas</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Flujo de Control</h4>
<div role="group" aria-label="Código" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>Input del Jugador
</span></span><span>       ↓
</span><span>┌─────────────────┐
</span><span>│ Dirección (A/D) │ → Ruedas Direccionales
</span><span>└─────────────────┘
</span><span>       ↓
</span><span>┌─────────────────┐
</span><span>│ Acelerar (W)    │ → engine_force (según marcha)
</span><span>└─────────────────┘
</span><span>       ↓
</span><span>┌─────────────────┐
</span><span>│ Frenar (S)      │ → brake
</span><span>└─────────────────┘
</span><span>       ↓
</span><span>┌─────────────────┐
</span><span>│ Cambio (Q/E)    │ → marcha_actual
</span><span>└─────────────────┘
</span><span>       ↓
</span><span>    Actualizar UI</span></code></pre></div></div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📝 Notas del Desarrollador</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">El sistema está optimizado para funcionar a 60 FPS</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Las marchas se pueden cambiar en cualquier momento (no hay restricciones)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">La neutra es útil para descensos sin aceleración</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Los valores de potencia están balanceados para un gameplay arcade-realista</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🎯 Próximas Características (Roadmap)</h3>
<ul class="contains-task-list">
<li class="task-list-item"><input disabled="" type="checkbox"> Sistema de embrague automático</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Daño por sobrevelocidad en marchas bajas</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Sonidos de motor según RPM</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Cambio automático de marchas (modo automático)</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Derrape con freno de mano</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"></p><!--EndFragment-->
</body>
</html>🚗 Sistema de Vehículos - Documentación
📋 Índice

[Descripción General](https://github.com/rabu-dev/racingcar/wiki/_new#descripci%C3%B3n-general)
[Controles](https://github.com/rabu-dev/racingcar/wiki/_new#controles)
[Sistema de Marchas](https://github.com/rabu-dev/racingcar/wiki/_new#sistema-de-marchas)
[Configuración](https://github.com/rabu-dev/racingcar/wiki/_new#configuraci%C3%B3n)
[Instalación](https://github.com/rabu-dev/racingcar/wiki/_new#instalaci%C3%B3n)
[Características Técnicas](https://github.com/rabu-dev/racingcar/wiki/_new#caracter%C3%ADsticas-t%C3%A9cnicas)
[Resolución de Problemas](https://github.com/rabu-dev/racingcar/wiki/_new#resoluci%C3%B3n-de-problemas)
