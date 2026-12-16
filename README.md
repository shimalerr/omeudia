# O meu dia

Dashboard pessoal para o telemóvel: agenda e lembretes do Google, hábitos com sequências, quiz de cultura geral (3 rondas por dia), contagens decrescentes e o tempo no Porto.

- Abre em https://shimalerr.github.io/omeudia/
- 4 páginas lado a lado (Hoje, Agenda, Hábitos, Quiz): desliza o dedo para o lado ou toca na barra de baixo.
- Desenho comum com a app Finanças: fonte Geist (em `fonts/`), topo colorido em cada página, barra de baixo igual.
- Botão de engrenagem no Hoje: tema, cor de destaque, o que aparece no Hoje e que páginas mostrar (localStorage `omd_cfg`).
- Os dados ficam no telemóvel (localStorage). Usa "Guardar cópia" no fim da página Hoje.
- Perguntas do quiz em `perguntas.js`.
- Ao mudar a app, sobe a versão do `CACHE` em `sw.js`.
