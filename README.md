# HC Cuidados Paliativos

Aplicación web para la historia clínica de cuidados paliativos basada en el
formulario MSP-DNEAIS/HCU-form. 058 del Ministerio de Salud Pública del Ecuador,
con escalas, consentimiento informado (Form. 024), órdenes y receta.

**Este repositorio no contiene datos de pacientes.** Los datos se guardan en
Supabase, protegidos por inicio de sesión y Row Level Security. La clave
incluida en `index.html` es la clave pública (publishable) de Supabase, diseñada
para usarse en el navegador.

Bibliotecas incluidas: CIE-10 en español (paquete npm `cie10`, licencia MIT) y
Cuadro Nacional de Medicamentos Básicos, 12.ª revisión (MSP / CONASA, 2026).
