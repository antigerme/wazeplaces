# Changelog

Mudanças relevantes do **Waze Places**, das mais recentes pras mais antigas.

A versão que o app mostra no fim da Ajuda é um **serial de zona DNS** (`YYYYMMDDnn` → exibido como `v2026.07.24-01`): data da build + revisão do dia. Ela cresce sempre e diz *de quando* é o código que está rodando no seu celular. Fonte única: `js/version.js`.

Formato inspirado no [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

---

## v2026.12.09-01
**Diagnóstico: o diário de sessões não se enche mais com variações de segundos do prazo do Waze.** O prazo do cookie vinha com 2 a 3 segundos de diferença entre uma resposta e outra, e o diário anotava cada uma como se o prazo tivesse mudado: num diagnóstico de 16 dias, 34 das 40 linhas eram o mesmo prazo. Com isso, a marca de «a sessão já estava ativa» saía do diário, e o relatório da sessão que caiu ficava sem a duração dela. Agora só uma diferença de um minuto ou mais conta como prazo novo (um login novo, por exemplo). Nada muda na tela, no aviso «sua sessão vence…» nem para quem usa o app.

## v2026.11.27-06
**Demo: quem cria é quem o app já considera de confiança, L5+ com área gerenciada (ou staff).** Antes só L6+ criava a demo; agora o nível é o mesmo de aprovar foto, excluir foto, corrigir nome e recusar autor sozinho, e a linha «Demo para apresentação» das Preferências aparece pra esse nível. O servidor confere de novo na criação, e a frase de recusa cita o nível pelo número do app (nas quatro línguas), sem escrevê-lo à mão. Se um dia o dono quiser separar os dois níveis, muda uma função só.

## v2026.11.27-05
**/status: o número de instalações da extensão agora se atualiza no build.** O número era fixo no código (99, medido à mão em 23/11) e já estava defasado: a loja mostra 105. Agora `npm run js` lê a página da loja da extensão antes de gerar e reescreve o número quando ele mudou. No CI não busca (o número da loja reprovaria a conferência dos arquivos gerados), sem rede segue com o último número e nunca derruba o build.

## v2026.11.27-04
**Mudança interna: `MIN_RANK_DESTRUTIVO` agora se chama `MIN_RANK_CONFIAVEL`.** É o mesmo número (L5 com área gerenciada, ou staff) e as mesmas regras; só o nome mudou, porque ele passou a dizer quem é de confiança no app e não só quem pode agir de forma destrutiva. Nada muda para quem usa.


## v2026.11.27-03
**Demo: os convidados recebem exatamente a fila do apresentador.** Antes a demo coletava os pedidos por conta própria no servidor (só a primeira página, na ordem do Waze), e isso podia divergir da fila que o apresentador teria triando de verdade: o app lê todas as páginas, ordena e tira o que já foi decidido. Agora o app manda quais são os próximos pedidos da fila dele, e o servidor os busca no Waze e monta a demo **na mesma ordem**: o primeiro é o card que o apresentador está vendo. Se outro editor decidir um deles no meio, o próximo da fila ocupa o lugar. Com a fila vazia ou ainda carregando, o app avisa em vez de criar uma demo vazia. O diálogo diz «os próximos pedidos da sua fila, na mesma ordem».

## v2026.11.27-02
**«Área gerenciada» passa a filtrar de verdade.** O filtro «Área gerenciada» não estreitava nada: o Waze ignora o `managedAreaId` quando vem junto do país, e a fila do país inteiro aparecia, qualquer que fosse a área (nas três áreas testadas, 500 pedidos, igual a sem filtro). As áreas de outro país, como Mendoza e San Luis, mostravam a fila do Brasil. Agora a busca manda a área como lista e sem país, e cada área mostra os pedidos dela (medido com as 9 áreas de uma conta L6+AM). O estado continua estreitando dentro da área.

## v2026.11.27-01
**Demo: segue o filtro «Residenciais».** Até aqui a demo tirava os locais residenciais sempre, qualquer que fosse o filtro, e o diálogo de criar dizia «sem locais residenciais» ao lado de um filtro em «Indiferente» (e «Apenas residenciais» era ignorado em silêncio). Agora o filtro vale como está: casa entra quando o filtro deixa, e o resumo do diálogo mostra «Apenas residenciais» ou «Excluir residenciais» com os mesmos nomes do painel de Filtros. O que o convidado vê não mudou: continua sem autor, sem texto livre, com ids sintéticos. No palco, depois de mandar um recado o foco sai do campo na hora (um Espaço digitado logo em seguida podia cair no campo escondido e não revelar nada).

## v2026.11.25-05
**Demo: o palco cabe em janela de verdade, e a criação no celular fala a verdade.** O palco passou a ser medido também em 1366×650 (um laptop com a barra do navegador), 1280×720 e 1024×768 (espelhamento de projetor): a 650 de altura o painel lateral cortava ~60 px calado, e agora a janela baixa ou estreita compacta o painel (a 1366×768 inteira nada muda). Botão «Tela cheia» no topo do palco, e o **PageDown** do passador de slides avança como o Espaço (PageUp não faz nada: não há voltar). Quem cria a demo num **celular** lê, antes e depois, que o palco só abre naquele aparelho (a chave não sai dele) e que, pra projetar, a demo se cria no computador; o `/palco` numa janela estreita diz isso em vez de mostrar uma tela cortada.

## v2026.11.25-04
**Demo: o palco do apresentador (`/palco`).** A tela que o apresentador projeta: o saguão com o QR grande (e o código de 6 símbolos sob demanda, que abre a mesma sala), a contagem, o pedido em foco com o mapa e a foto, quantos já votaram, o tempo, a revelação das barras com «a sala escolheu…» e quantos acertaram o palpite, a pausa, o recado pra sala e, no fim, o resultado em três quadros: pedidos (do mais unânime ao mais dividido, com o ↗ pro WME), pessoas e prêmios leves, e o resumo da sala em números. **Tudo pelo teclado**: Espaço ou → para revelar e avançar, P pausa, R manda um recado, 1·2·3 é o seu voto escondido. **Pensado pra ser projetado**: o seu voto aparece só como «registrado» até a revelação; no modo «cada um no seu ritmo» a divisão dos votos só aparece no fim (ao vivo ela orientaria quem ainda está votando); o apelido de quem entrou nunca vira código na tela; a chave da demo nunca é escrita na tela nem no endereço. O palco abre numa aba própria (por isso não mexe nas decisões do app) e solta o controle quando você dá «Sair» no app.

## v2026.11.25-03
**Demo: o apresentador cria a demo pelo app.** Quem é L6+ com área gerenciada (ou staff) ganha, no fim das Preferências, a linha «Demo para apresentação» com o botão «Criar…». O diálogo diz de onde vêm os pedidos (os do seu filtro atual, até 30, sem locais residenciais), deixa escolher «Todos juntos» (um pedido por vez, com revelação e palpite) ou «Cada um no seu ritmo», o tempo por pedido (sem limite, 10, 20 ou 30 s) e se você também vota, escondido. Criada, o diálogo mostra o botão **«Abrir o palco»** — um link comum, que nenhum bloqueador de popup barra. **A chave de condução da demo fica só neste aparelho**, nunca vai pra URL nem pra tela, o diagnóstico a omite, e o «Sair» (ou a troca de conta) a apaga. O palco em si é a próxima etapa.

## v2026.11.25-02
**Demo: bastidores da tela do apresentador.** A sala passou a guardar quando a triagem começou e a calcular, no servidor, o resultado que o palco vai projetar: pedidos «unânimes» e «divididos» (uma regra só pra etiqueta, pra ordem e pro resumo), prêmios leves sem ranking (cada pessoa ganha no máximo um, só entra quem votou em 2/3 dos pedidos e a sala precisa de 3 pessoas assim), países informados (sem caixa nem acento) e, no modo «cada um no seu ritmo», o ritmo da sala. **Duas coisas que a tela do apresentador não mostra mais**: o voto de referência do apresentador aparece só como «registrado» até o pedido ser revelado (a tela é projetada), e no modo livre a divisão colorida dos votos só aparece quando a demo acaba — ao vivo ela orientaria quem ainda está votando. O leitor do fluxo ao vivo virou um arquivo só, usado pela página do convidado e pela do palco.

## v2026.11.25-01
**A página do convidado da demo (`/demo`).** Quem apresenta o app numa palestra passa a ter uma sala: os convidados abrem o link (ou digitam um código de 6 símbolos), escolhem um apelido — sem login — e triam, no próprio celular, os mesmos pedidos reais, com o card e o gesto do app (← ✕ · → ✓ · ↑ pular). **Nada vai ao Waze**: o voto vai pra sala, o Desfazer não existe (vale a primeira escolha) e o texto livre e o autor do pedido nunca chegam ao convidado. No modo *sincronizado* todos veem o mesmo pedido, com contagem 3-2-1, barra de tempo, palpite («adivinhe a sala») e a revelação de como a sala votou; no modo *livre* cada um vai no seu ritmo. Recado do apresentador, pausa e reconexão automática (a conexão ao vivo cai e volta sozinha, até com o servidor reiniciado) já funcionam. A tela do apresentador, dentro do app, é a próxima etapa.

## v2026.11.23-02
**O `/status.html` dizia "atualizado há 413 min" do lado do selo "dados ao vivo" — achado medindo em produção.** A contagem de sessões e de «Manter conectado» só era regravada quando o NÚMERO mudava; com a contagem estável por horas (madrugada, comunidade pequena), o carimbo `atualizadoEm` ficava congelado enquanto o relógio seguia andando — e o mesmo sintoma esconderia um cron de verdade MORTO, já que a página não distinguia os dois casos. Agora o cron regrava de novo depois de 4h sem mudança nenhuma (um "heartbeat", no máximo 6 escritas extras de KV por dia — bem dentro da cota de 1.000/dia), só pra provar que a varredura rodou; "atualizado há" formata em horas e minutos quando passa de 1h; e passando de 5h sem nenhuma gravação (nem o heartbeat — a folga extra evita acusar uma página saudável nos minutos antes do heartbeat fechar), os dois selos "ao vivo" viram "dados desatualizados" — cor e texto juntos, nunca só a cor.

**O rótulo "Editores com sessão ativa" estava errado — vira "Sessões ativas".** É contagem de SESSÕES, não de pessoas (o próprio gráfico logo abaixo já dizia "Sessões ativas" pro mesmo número — duas nomenclaturas pro mesmo dado). Com a Passagem do computador (QR → celular), um editor comum hoje abre duas sessões pra uma só pessoa.

## v2026.11.23-01
**O número de instalações da extensão no `/status.html` foi atualizado** (98 → 99, medido de novo na página pública da Chrome Web Store). Continua sendo um valor manual: não existe API pública pra isso, e buscar esse número a cada build quebraria a reprodutibilidade do `npm run html` (o mesmo commit geraria páginas diferentes dependendo de quando o build rodou) e dependeria de uma página externa que pode mudar de estrutura sem aviso.

---

## v2026.11.21-03
**O portão dos recursos destrutivos baixou de L6+AM pra L5+AM.** Aprovar a foto nova, excluir uma foto do local, corrigir o nome e a recusa automática passam a exigir **L5 + Area Manager** (ou staff), em vez de L6. O resto não muda: a decisão continua inteira na tela (a foto ou a fachada ampliada é o dado completo), e quem não tem o nível simplesmente não vê os botões — as duas conquistas **Curador** e **Corretor** seguem com o mesmo portão.

---

## v2026.11.20-01
**Login pela extensão do Chrome volta a ver a passagem do computador.** Numa versão anterior (não publicada), o app passou a pular a tela «Este app é feito para o celular» pra quem entrava pelo ACESSAR do WME, por uma suposição errada — a de que quem usa a extensão quer usar o app ali mesmo, no computador. Na prática, quem clica em ACESSAR também quer chegar ao celular: a extensão só existe no WME porque é lá que o cookie do Waze vive, não porque a pessoa quer triar no computador. Login pela extensão volta a mostrar a passagem e o QR já pronto, exatamente como o login pelo `cookies.txt`.

## v2026.11.16-01
**No computador, a fila só carrega depois do «Continuar».** A tela de passagem cobre o card, mas o app ainda buscava os pedidos por trás dela a cada abertura, uma chamada ao Waze (e ao servidor) que ninguém via, já que quase todo mundo abre o app no computador só para conectar o celular. Agora, com a passagem na tela, nenhuma busca sai: nem a da abertura, nem a do ↻, nem a página em segundo plano. Ao tocar em «Continuar neste computador» (ou ao estreitar a janela, quando o card volta), a fila carrega naquele momento, uma vez só. Depois da primeira escolha, a passagem não volta mais e o app abre como sempre.

- **O que muda para quem usa o computador de verdade:** na primeira vez, o toque em «Continuar» mostra o carregamento por um instante antes do primeiro card, em vez de o card já estar pronto. Nas aberturas seguintes nada muda.
- **Não muda nada** no celular, no tablet nem no notebook com tela de toque, que nunca veem a passagem.
- Alargar e estreitar a janela não refaz a fila.

## v2026.11.15-04
**No computador, o app vira a ponte para o celular.** Quase todo mundo que abre o app no computador só quer chegar ao celular (a extensão só existe lá, e colar o `cookies.txt` num celular é inviável). Agora, num computador com mouse e a janela de 900 px ou mais, o app mostra uma tela de passagem no lugar do placar e do card: «Este app é feito para o celular», com o QR para conectar o celular, três passos (apontar a câmera, tocar no link, adicionar o app à tela inicial) e o aviso de que depois disso o celular fica conectado e não precisa voltar ao computador.

- **Logo depois de entrar** (pela extensão ou pelo `cookies.txt`), o QR já aparece pronto, sem nenhum toque. Nas aberturas seguintes, o QR sai com um toque em «Mostrar QR para o celular», para não gastar uma gravação à toa. O QR vale 5 minutos; vencido, ele apaga e aparece «Gerar outro código». «Sem câmera? Mostrar um código» abre o diálogo de sempre.
- **«Continuar neste computador»** devolve o card e lembra a escolha neste aparelho, então quem tria no computador não vê a passagem de novo. O «Sair» desfaz a escolha, como o resto das preferências.
- **Enquanto a passagem está na tela, o card não recebe decisão.** As setas do teclado não rejeitam, marcam nem pulam um pedido que ninguém está vendo.
- **Não muda nada** no celular, no tablet nem no notebook com tela de toque. Em janela estreita (menos de 900 px) o card volta sozinho, e ao alargar a passagem volta.

## v2026.11.15-03
**O selo «✕ N» do autor mostrava sempre uma rejeição a menos no card seguinte.** Você rejeitava um pedido de um autor que já tinha ✕ 5, o card seguinte do mesmo autor entrava com ✕ 5, e a lista do Histórico já dizia 6. O card seguinte entra na tela no mesmo instante do gesto, e a rejeição só entra na contagem quando o Waze confirma; ninguém redesenhava o selo depois. Valia também com o Desfazer desligado, só que por menos tempo (a demora da resposta do Waze). Agora, quando a rejeição é confirmada, o selo do card da frente e o do card de baixo, se forem do mesmo autor, são refeitos com o número certo (✕ 5 vira ✕ 6 na hora em que o Waze responde). Nada fica mais lento: o ✕ continua passando para o próximo card sem esperar, e a contagem segue sendo a das rejeições confirmadas. Efeito colateral bom: o selo vira rosa e passa a abrir a folha da recusa automática (a partir de 4) uma rejeição antes do que fazia.

**O ✓ num pedido que já está lido deixa de ir ao Waze.** Com "Apenas pedidos não lidos" desmarcado, o card de um pedido que o Waze já diz lido mostra a faixa «Já marcado como lido»; o ✓ (botão, arraste ou tecla) mandava a marcação de novo e ainda somava em "Lidos", no Histórico e nas conquistas uma leitura que não aconteceu agora. Agora o ✓ ali só passa pro próximo card: nada vai ao Waze, o placar não conta, não abre a janela do Desfazer (não há o que desfazer) e não há aviso (a faixa do card já disse). O "Restam" não desce, porque o pedido segue pendente no Waze, como no Pular. O ✕ e o ↑ continuam valendo nesse card. É a mesma regra que o "Marcar todos" já seguia com os já lidos.

**O modo dev ficou capaz de dizer, sozinho, o que a página fez durante um gesto.** Até aqui o diagnóstico tirava uma foto do estado no instante em que o arraste cruzava o limiar, e o problema das faixas finas do Android aconteceu depois, na saída do card, e também pelo ✓ e ✕. Só o vídeo dizia quando e quanto. Só com o modo dev ligado (quem não liga não paga nada):

- **Gravador de gestos.** Cada arraste, ✓, ✕ e volta é gravado quadro a quadro, até 300 ms depois do fim: o tamanho rolável da página nos dois eixos, o pico e quando veio, se a rolagem ou o zoom se mexeram e o `overflow` no pico. O relatório leva os últimos 20, e cada captura (inclusive a do botão do modo dev) leva os 8 últimos. Ao ver o problema, toque no botão e o ZIP já traz o que aconteceu naqueles segundos.
- **Sonda de barras de rolagem.** O relatório diz se o aparelho usa barras clássicas (que ocupam largura) ou de sobreposição, e a espessura. A emulação de celular não desenha as de sobreposição; o aparelho de verdade desenha.
- **Alerta do gesto.** Um gesto que faz o tamanho rolável da página crescer vira o alerta `gestoCresceuTamanhoRolavel` no relatório, e o triador (`diag-resumo`) ganhou a seção GESTOS, que marca esses gestos.

## v2026.11.15-02
**A faixa clara na direita e embaixo, ao arrastar rápido (ou tocar no ✓), tinha outra causa além da que a v2026.11.07-01 tratou.** O vídeo e o diagnóstico do dono, na versão anterior, mostraram duas barras de rolagem retas de 10 px, na cor do polegar do tema escuro: uma à direita e uma embaixo, pelos ~0,35 s da saída do card. A página já estava com a rolagem cortada, mas o conteúdo continuava crescendo (82 × 167 px na captura): no Android o Chrome desenha as barras pelo **tamanho rolável**, não pela rolagem permitida.

- **O conserto:** enquanto o card está no ar, o `body` recorta o que sai dele, e a página deixa de crescer. O card sai igual, só que o excesso não chega mais à janela. Medido no navegador: em todas as saídas (arraste, ✓, ✕, volta) o excesso passou de 689 × 36 px para zero.
- **No modo dev:** o alerta `paginaRolaComCardNoAr` agora dispara pelo excesso, mesmo com a rolagem cortada. Era o caso da sua captura, e o alerta antigo ficava calado.
- **Não medido:** o aparelho de verdade. A emulação do Chromium não desenha as barras do Android, então a confirmação fica por conta de quem testa no celular.

## v2026.11.15-01
**O selo `✕ N` de autor reincidente vira rosa, e abre a folha da recusa automática, a partir de 4 rejeições (era 6).** Entre 2 e 3 o selo segue cinza, só contando. Quem já tem o interruptor "Recusar sozinho" liberado (L6+AM) chega a ele duas rejeições antes, pelo card. A lista de autores do Histórico não muda: lá o interruptor já existe pra todo autor listado.

## v2026.11.07-01
**As linhas brancas finas na lateral direita e embaixo, ao puxar o card rápido pra direita, eram barras de rolagem da página.** O card que sai gira e passa da borda da tela; pra direita esse excesso fazia a página ganhar rolagem pelos ~350 ms da saída, e o app desenhava as barras. A da direita e a de baixo aparecem juntas, por isso a impressão de duas linhas. Medido num celular de 393×740: a página ganhava até 689 px de largura e 36 de altura pra direita; pra esquerda, **nenhuma** largura mas ainda ~35 px de altura (o canto girado desce dos dois lados, então o ✕ também mostrava a barra vertical); parada, nada. **O mesmo acontece pelos botões ✓ e ✕**, que fazem a mesma saída. O vídeo do dono mostra a barra de baixo ocupando 40% da largura no quadro logo depois do puxão.

- **O conserto:** enquanto o card está sendo arrastado, saindo ou voltando pro lugar, a página não ganha barra de rolagem (só nesse intervalo). O lado de **largura** é cortado sempre; o de **altura** só se a página não rolava antes, porque em tela baixa ou com texto grande ela rola de propósito, e cortar aí fazia a rolagem pular pro topo e a coluna alargar no meio do arraste (medido a 360×740 com texto 1,5×: a rolagem ia de 19 px a 0). Vale também pro ✕ e ✓ por botão e pelas setas do teclado, que fazem o mesmo gesto de saída.
- **Barra da página no tema escuro:** ela saía com as cores do tema claro (quase branca sobre o fundo escuro), porque a regra do tema escuro não alcançava o próprio `<html>`. Agora segue o tema, em qualquer barra que um dia apareça.
- **No Safari/WebKit, o card que volta pro lugar deixava a página 29 px mais larga, calado:** o navegador guardava o overflow do card girado depois da volta (medido, com ou sem o corte). O fim da volta agora manda o card recalcular o overflow, sem esconder nada nem tirar o foco.
- **Pra quem usa o modo dev:** o diagnóstico passa a registrar o excesso de rolagem da página e acusa o alerta `paginaRolaComCardNoAr` se, com o card no ar, a página ainda tiver barra. A captura do arraste cai exatamente nesse instante.

## v2026.10.26-03
**As capturas da instalação foram refeitas com a tela de hoje.** São as imagens que o Chrome mostra quando oferece instalar o app, e as três miniaturas da tela de entrada saem delas. As de antes eram de agosto: mostravam o botão de tema, um cabeçalho sem ↻ nem funil e o diálogo antigo de «Filtros e Preferências» com três abas.

- **O mesmo jeito de antes:** a fila real, lida só pra leitura com a conta do dono, em inglês (o Chrome não deixa variar as capturas por idioma), no tema escuro, num celular de 390 px e no computador. O nome de quem mandou cada pedido aparece como «wazer», e a foto de perfil do dono ficou de fora. Escolhidas sem rosto, sem placa legível e sem telefone de pessoa.
- **As seis telas:** um local novo com foto, uma foto nova ao lado das que o local já tem, o mapa com o antes e o depois, as mudanças propostas, os Filtros novos (os tipos de pedido em chips, por Local e Foto) e o app no computador.
- **Num celular de até 400 px o logo não aparece no cabeçalho** quando a pessoa está logada (é o espaço do nome, desde a v2026.10.20-03), e as capturas mostram isso como é.

## v2026.10.26-02
**O botão de tema (☀/🌙) saiu do cabeçalho** (decisão do dono, com o mockup e a medida na mesa). O tema agora se escolhe só nas Preferências, na linha **Tema** (Auto · Claro · Escuro), que chegou na v2026.10.26-01. O botão era o que tirava o app do «Auto» sem avisar: um toque fixava claro ou escuro, e o app parava de seguir o aparelho.

- **O nome no cabeçalho ganha os 44 px do botão.** Medido com o botão escondido: no Galaxy Fold, `antigerme` cabe inteiro (antes, 40 de 60 px), e com o ícone de gente o nome passa a aparecer (antes, só a foto); a 320 px com o ícone, `antigerme` cabe inteiro (antes, 36 px); a 360 px e no aparelho do dono, `world_12345678` cabe inteiro com o ícone (antes, 60 e 71 de 96 px).
- **O que custa:** trocar o tema leva 3 toques (seu nome → Preferências → Claro ou Escuro) em vez de 1; no «Auto», quem quer o escuro à noite já tem isso pelo próprio aparelho. Na tela de entrada (sem login) não há como trocar o tema: vale o do aparelho.
- **Não testado:** aparelho de verdade e teclado virtual (a validação é no navegador emulado e nos testes).

## v2026.10.26-01
**Filtros e Preferências, reorganizados.** Feito em 24/10 (pedido do dono: «faça o que achar melhor e me entregue pronto») e segurado antes de ir ao ar; em 26/10, depois de ver os mockups de cada mudança, o dono liberou as seis («pode colocar tudo em produção»). A main de antes segue na branch `rollback`. Cada parte é UM commit e desfaz com `git revert` do commit dela.

- **O funil abre só os Filtros, e o seu nome abre o Histórico e as Preferências.** Era uma janela só com três abas e dois jeitos de confirmar, e um furava o outro (medido): o filtro mudado e não aplicado sumia, calado, no «Fechar» das outras abas, e a preferência mudada continuava mudada no «Cancelar» dos Filtros. Agora os Filtros são um formulário (Cancelar · Aplicar) e o seu nome e a sua foto, no topo, viram um botão que abre o Histórico e as Preferências (aplicam na hora: Fechar). O ponto âmbar da conquista nova passou do funil pro seu nome, que é onde o Histórico abre. Abrir pelo nome não faz nenhum pedido ao servidor (medido: zero). A largura do nome no cabeçalho é a mesma de antes em todas as 32 combinações medidas (280 a 412 px, com e sem o ícone de gente).
- **Tipos de pedido em botões-filtro, em dois grupos:** Local (Novo · Atualização · Marcado · Excluir) e Foto (Nova · Sinalizada · Excluir). Eram sete linhas, mais altas que a área visível inteira do diálogo no iPhone SE. Marcado tem ✓ (não é só cor), e o leitor de tela ouve o nome inteiro («Novo local»).
- **«Minha área» vem antes de país, estado e área gerenciada** (que ela desliga) e, ligada, os esconde; a descrição deixou de falar em «bbox» e diz que a área gerenciada também deixa de valer.
- **Os Filtros encolheram**, em telas de rolagem: 4,9 → 3,9 no Galaxy Fold, 6,0 → 4,4 no iPhone SE, 3,5 → 2,9 num celular de 360 px e 2,5 → 2,0 num de 412.
- **Histórico:** a legenda «Lidos · Rejeitados» foi pra logo acima dos números que ela explica (ficava acima do cartão da patente, a uns 180 px deles).
- **Preferências: linha de Tema (Auto · Claro · Escuro).** O botão do cabeçalho continua alternando claro e escuro, mas depois do primeiro toque o app nunca mais voltava a seguir o aparelho; o «Auto» devolve isso.
- **Não mudou:** a lista de autores segue depois das conquistas (mexeria no foco do teclado das conquistas, e o ganho é pequeno); o seletor de idioma segue também na Ajuda, e o «Sair» também.
- **Não testado:** teclado virtual e aparelho de verdade — a validação foi no navegador emulado (Chromium e WebKit) e nos testes.

## v2026.10.20-03
**O perfil no cabeçalho das telas estreitas ganha largura sem custar altura** (a decisão 2 do dono, o que ficou depois de a segunda fileira ser desfeita). Medido na tela real: com o ícone de gente aparecendo, o Galaxy Fold fechado (280 px) deixava **12 px pro perfil inteiro** — o avatar virava um oval de 12×32 e o nome sumia — e a 320 px o nome ficava com 12 px. Duas regras de CSS, as duas só com o perfil na tela: (1) até 400 px o bloco da marca, que já media 0 px mas guardava um vão de 8 px, sai do fluxo (`position: absolute`, e não `display: none`: o `<h1>` segue na árvore de acessibilidade); (2) até 340 px a margem lateral do cabeçalho desce de 1rem a 0,5rem — o botão do canto tem 44 px com o ícone de 24 px no meio, então o traço do ícone segue a 18 px da borda. **Sem custo de altura** (o cabeçalho continua com 69 px e o card não se mexe). Resultado: avatar redondo de 32 px no Fold com o ícone (era 12), nome do Fold sem o ícone de 16 a 40 px, nome a 320 px com o ícone de 12 a 36 px, e a 360 px o `antigerme` aparece inteiro (52 → 59 px). Acima de 400 px nada muda. O nome inteiro do Fold com o ícone ainda não cabe (28 px sobram depois de cinco botões de 44 px); isso só se resolve tirando um botão, e fica com o dono. Smoke de layout com controle (regras desligadas → o avatar do Fold volta a ser esmagado) e guard de fonte.

## v2026.10.20-02
Seis das oito decisões de tela que ficaram com o dono, aplicadas como ele pediu («faça tudo que achar melhor/recomendado»). Cada uma é UM commit, e **desfaz com `git revert` do commit dela**, sem mexer nas outras. A oitava parte (o aviso do 1º ✕/✓ cobrindo o placar com o celular deitado) fica como está. Medido no Chromium emulado; iPhone de verdade, Safari e teclado virtual ficam para quando a turma usar.

- **Celular deitado muito baixo (568×320, o iPhone SE de 1ª geração):** passa à planta deitada que os outros celulares deitados já tinham — foto na coluna da esquerda, texto à direita, ✕ ↑ ✓ presos sob a foto. Antes, no estado normal o texto do pedido nem aparecia (20 px) e, com o aviso de sessão ou o treino, os botões saíam da tela. Os 4 estados medidos: botões sempre à vista, nome do local inteiro. Só muda a faixa de 560 a 599 px de largura. O «Disponível offline» ganhou cobertura para a foto mais estreita (piso da faixa de larguras de 224 para 192 px).
- **Galaxy Fold, o perfil numa segunda fileira — NÃO aplicado, e este é o motivo (na v2026.10.20-03 entrou outra saída, sem custo de altura):** a regra funcionava (nome inteiro de 59 e 97 px, avatar de 32×32), mas o Fold não tem altura de sobra: com o cabeçalho de 105 px, e mesmo compactado a 89 px, os cards de reporte (e pedidos reais da França e do Brasil) voltavam a rolar por dentro, o que mata o arraste pra cima. O smoke de layout reprovou 12 casos, e o commit foi revertido. O defeito segue: com o ícone de gente na tela, o nome do perfil tem 12 px no Fold. Saídas que sobram, todas pedem decisão: avatar sozinho (sem o nome), ou esconder o nível, ou abrir mão de um botão do cabeçalho no Fold.
- **Pedido que um colega mandou, na conversa:** o ✕ (Esc, fundo) da folha devolve a conversa de onde ela veio, com o pedido preso na tirinha, em vez de largar a pessoa no card. É uma troca de camada (o voltar do aparelho segue fechando camada por camada) e não pede o histórico de novo quando nada chegou — zero idas ao servidor, medido. O voltar do aparelho fecha a folha e fica na tela do card (reempilhar nele quebraria o histórico).
- **Ajuda:** o título e o ✕ ficam presos no topo do cartão, nos dois temas. Antes, lida até o fim, o ✕ ficava a ~3.100 px acima. Custo: ~76 px de leitura a menos de cada vez.
- **Categorias:** a categoria crua (`RESIDENCE_HOME`) quebra depois do «_» em vez de no meio da palavra (39 de 51 pedidos reais no Fold, 50 em francês). O texto segue o do WME.
- **Foto do card pelo teclado:** a foto vira um botão focável (Tab, Enter e Espaço ampliam; o Enter segurado abre uma vez só), com anel de foco e nome nos 4 idiomas. Uma parada a mais no Tab em cada card.
- **Mini-mapa:** a barra de escala some quando a legenda a cobre (mapa baixo, no Fold); a escala inteira continua no mapa ampliado.
- **«Entendi» do «Como funciona» (e os botões dos diálogos que rolam):** a fileira de botões fica presa embaixo do cartão sempre que ele rola, também lado a lado — o «Entendi» do primeiro diálogo de todo aparelho estava abaixo da tela no celular deitado. (Decisão do lote 26, que esperava resposta.)

## v2026.10.20-01
- **Servidor próprio (VM):** as sessões e a chave de criptografia deixam de ficar no `/tmp` (que muitas distros limpam no boot e que o systemd esvazia a cada reinício do serviço — e perder a chave desloga todo mundo). Agora ficam no diretório de estado do systemd (`StateDirectory=`) ou em `~/.waze-places`. O exemplo de serviço do README ganhou o endurecimento padrão do systemd e a chave num arquivo só do root. Quem já passa `SESSION_DIR` e `SESSION_KEY_FILE` não muda nada.
- **Cloudflare:** a URL `*.workers.dev` e as de prévia ficam desligadas (`workers_dev: false`, `preview_urls: false`): o app só atende pelo domínio próprio, atrás do WAF.
- **Documentos:** o histórico dos lotes de correção saiu do `CLAUDE.md` (606 → ~515 KB) para `docs/lotes.md`, e os PDFs de `docs/` foram refeitos a partir dos textos atuais.
- **Confirmado em produção:** o «Manter conectado» nasce ligado e o «Sair» devolve ao ligado; a extensão 0.3.4 está publicada na Chrome Web Store.

## v2026.10.17-13
- **Teclado:** o mini-mapa do card (que se anuncia «botão» e está no Tab) agora abre com Enter e Espaço, como o toque; Ctrl/⌘/Alt continuam do navegador. A foto do card ainda não abre pelo teclado (decisão do dono: muda a Ajuda ou o foco visível).
- **Toque:** os selos «Ver +N» e «✕ N» (17 px de altura) ganham área de toque invisível de 25 px, sem mudar o desenho. Foram medidas duas extensões: a de 14 px cobria o chip vizinho quando os selos quebram de linha no Fold, então ficou 4 px.

## v2026.10.17-12
- **Servidor:** `excluir-foto` com `action` desconhecida (`'Preparar'`, `true`, `'prepare'`…) respondia como EXCLUSÃO e apagava a foto; agora é 400 `srv.err.badAction` (o app só manda `'preparar'` ou nada).
- **Textos:** «sessão» no lugar de «pessoa/gente» nos últimos comentários da capacidade; o «+» do contador de pendentes (pt) sem a palavra «sinal»; números e comentários de doc conferidos (smoke de layout 5×4×7, 9 pulos do Chromium, `/#pair=`, `css/app.css`).
- **CHANGELOG:** a seção «Versões publicadas sem entrada própria» lista os 15 seriais que faltavam.

## v2026.10.17-11
- **Pareamento:** colar o código também apaga o erro da tentativa anterior (digitar já apagava; o colar cancela a inserção e não dispara o evento).
- **Textos:** «sessão», não «pessoa», nos comentários da capacidade; o `wrangler.jsonc` aponta pra tabela única; o estado da auditoria foi posto em dia.

## v2026.10.17-10
- **Fila (desfeito):** buscar no `online` quando a fila chega a 1–3 cards foi tentado e **desfeito**: o `online` chega antes do sinal, a busca falhava, marcava o «lie-fi» e travava ✕ ✓ do card de foto sem sinal (smoke do offline, seção 6e). Limite conhecido, baixo: quem fica sem sinal com 1 card só vê a reposição na decisão seguinte.

## v2026.10.17-09
- **Treino:** o aviso do efeito (✕ ↑ ✓), que ficava 5 s no rodapé, deixa o toque passar: ele cobria os três botões e engolia o primeiro toque depois do gesto.
- **Francês:** «marquage en lot» também no aviso do treino (era «groupé»; o mesmo conceito tinha dois nomes).

## v2026.10.17-07
Terceiro retoque da rodada 29: três arestas pequenas do que entrou nos lotes 32–33 e os textos que ainda falavam de «pessoas».

- **Presença:** a conversa cuja primeira página ainda está no ar não paga o «lida» devido antes de a página chegar (a dívida fica, e a página a paga).
- **Fila:** quando a releitura acontece porque uma decisão pousou no meio da leitura, o «há mais» volta a valer durante ela (uma falha de rede ali largava o «Tudo limpo!» com pedidos pendentes).
- **Código de pareamento:** digitar de novo no campo apaga o erro da tentativa anterior («Digite o código…» ficava com o campo preenchido).
- **Textos:** o «Manter conectado» conta **sessões**, não pessoas (cada login é uma sessão; um aparelho com três logins conta três) — `wrangler.jsonc`, o módulo e o CLAUDE.md; a tabela de capacidade ficou numa só (no módulo) e a promessa com entrada e saída é ~80, não «~100». A Ajuda diz que o «Sair» apaga a chave **desta sessão**. O comentário do prazo do cookie e o estado da auditoria foram corrigidos.

## v2026.10.17-06

Rodada 28, o ponta a ponta (R28-8): três defeitos pequenos que mudam o que a pessoa vê. Cada um tem teste que reprova quando o conserto é desfeito.

### Corrigido
- **«Entrar» com o campo do código vazio não vai mais ao servidor** (R28-8-03): ia uma requisição do free tier só pra dizer «Código inválido ou expirado» de um código que ninguém digitou. Agora a mensagem é local: «Digite o código que apareceu no outro aparelho.» (4 idiomas).
- **Sem rede de verdade, a falha diz «Sem sinal»** (R28-8-04), o termo do resto do app, e não «Erro de conexão». Com `onLine` verdadeiro (que não prova rede) segue como antes.
- **O aviso «Sua sessão no app não vale mais» some quando a pessoa entra de novo** (R28-8-05): quem derrubava a sessão e entrava por código em poucos segundos via o aviso de queda, o «Sessão conectada» e o «pedido enviado» ao mesmo tempo.

### Com o dono (visual, pede mockup)
- A Ajuda não tem «Fechar» depois de lida até o fim: o ✕ está no cabeçalho rolante, a milhares de pixels acima (R28-7-01).
- No Fold (280 px), as categorias cruas quebram no meio do identificador (`RESIDENCE_HOM/E`, R28-8-01); e o toast «Link copiado» cobre o «Fechar» do pareamento (R28-8-02, família C14).

## v2026.10.17-05

Rodada 28 da auditoria (a completa, oito áreas, sobre a v2026.10.17-04 que está no ar). Os consertos dos lotes 29 a 31 conferiram em todas as áreas; sobraram defeitos pequenos e dois textos. Cada conserto tem teste que reprova quando desfeito.

### Corrigido
- **A leitura de várias páginas da fila relê uma vez do topo se uma decisão pousou no meio dela** (R28-2-01). O Waze calcula cada página sobre a lista do momento: uma decisão depois da página 1 e antes da 2 fazia os do topo da 2 subirem pra 1 (já lida) e nunca entrarem na fila, e a busca acabava em «Tudo limpo!» com pedido pendente. Alcance estreito (fila de mais de 500 e a ordem por distância trocada no meio da triagem), mas calado. Custo zero quando nada pousou; uma releitura quando algo pousou.
- **Conversa: a lista velha não quita mais o «lida» com o `abrir` ainda no ar** (R28-5-01): a mensagem vista no meio ficava não lida no Waze e quem mandou nunca via «Lida». **«Ver mensagens anteriores» não volta** depois de a conversa inteira já ter sido carregada (R28-5-02). **O anúncio da mensagem de outra pessoa, com a conversa aberta, respeita o teto de 4 s** (R28-5-03).
- **Colar texto enorme sem espaço no campo do código não trava mais a aba** (R28-1-01): o extrator tinha uma expressão quadrática (32 KB de «a-a-a…» levavam ~3 s); o texto é cortado em 4.000 caracteres.
- **A linha do «Manter conectado» nas Preferências diz «uma ou duas vezes por dia»** nos 4 idiomas (R28-1-02, R28-6-02), como o README e a Ajuda.
- **O Cron do Worker avisa no log** quando falta a `ENCRYPTION_KEY` ou ela é inválida (R28-6-05): antes saía calado, e na prova de produção seria indistinguível de «o Cron não disparou». Só texto fixo, nada da chave.
- **Testes**: o R6-1-10 da extensão não depende mais de um relógio de 30 ms (instável sob carga, R28-6-01); a faixa do jitter do servidor é amarrada à do `tools/waze-jitter.mjs` (R28-6-04); o `diag-resumo` não imprime `undefined` em captura montada à mão.

### Medido e refutado (nada a mudar)
- **`na-tiles` existe** (200 `image/png`; `usa-tiles` é 404): o mapa dos EUA e do Canadá está certo (R28 A-1). A medição está no `docs/waze-api.md` pra ninguém «consertar».
- **O 403 JSON do Waze não traz `Set-Cookie`** (hipótese R28-1): não há como ele trocar o cookie de uma sessão viva por um de visitante.

## v2026.10.17-04

Rodada 27 da auditoria (convergência, sobre a v2026.10.17-03 que está no ar). Os consertos do lote 30 conferiram (cada um com sabotagem que reprova); sobraram prazos escritos de forma diferente em telas diferentes e promessas de capacidade um pouco otimistas.

### Corrigido
- **O prazo da sessão guardada diz o mesmo em todo lugar** (R27-3-01): a Segurança da Ajuda, a nota da tela de entrada, o aviso do «Sair» que não chegou ao servidor e o LEIA-ME do diagnóstico (nos 4 idiomas e no aviso dentro do `diagnostico.json`) agora contam o prazo a partir do último uso **ou da última renovação** quando o «Manter conectado» está ligado, como a Privacidade já dizia.
- **A capacidade do «Manter conectado» é dita com a rotatividade** (R27-1-03): ~100 pessoas se a lista for estável, ~80 com folga se entra e sai gente a toda hora (com 100 vivas e ~5 trocas por dia, ~1 % das sessões passam de 24 h). O gargalo medido é a própria varredura (lote de 6 no teto de 20 s); a cota de escrita do KV é o limite seguinte. Acima disso o desenho precisa mudar (renovar as de carimbo mais antigo primeiro).
- **Um teste amarra o Cron do `wrangler.jsonc` ao `MANTER_CRON_MIN`** (R27-1-02): a fatia da vez usa o número da execução de 30 min, e um cron de outro intervalo faria a varredura pular fatias, sem erro. Sabotado, reprova.
- **Textos**: o README não promete mais que a região `world` «passa pra `na`» (ela é recusada com 400; cai em `row` e o perfil leva ao servidor onde a pessoa edita); o README diz que o «Manter conectado» renova «uma ou duas vezes por dia»; o CLAUDE.md lista o `{manterDias}` entre as variáveis do dicionário, diz «execução % K» (não «hora %») e que o 403 só apaga com a sessão de 20 h ou mais; o `docs/auditoria-2026-09.md` conta o estado de hoje e a Routine desligada; os dois docs históricos que diziam «~28 dias» ganharam a nota de que o valor do cookie morre em ~24–26 h.
- O carimbo da sessão é a hora da última gravação, não a idade exata do valor do cookie (o `renovarPrazo` regrava com `agora − 1 h`); o comentário do módulo diz isso e que o guard de 20 h erra a favor da entrada (R27-1-01).

## v2026.10.17-03

Rodada 26 da auditoria (convergência). Um auditor refez a medição da capacidade do «Manter conectado» com condições mais duras (carimbos iniciais espalhados, o teto de 20 s por execução, o Waze mais lento) e **não reproduziu o «0 % até 125 pessoas» da versão anterior**: a fatia escolhida pela chave da entrada dava 3–8 % de sessões acima de 24 h a partir de 100 pessoas (e 4 a 19 % no pior Waze). O número estava errado e o conserto estava incompleto.

### Corrigido
- **A varredura do «Manter conectado» agora escolhe a fatia da vez pela POSIÇÃO na lista ordenada**, não pela chave: as fatias passam a ter tamanho igual (antes eram desiguais, e o excedente esperava a visita seguinte, 6 horas depois). Medido por simulação do Cron por 8 dias com pessoas ausentes: **~100 pessoas com folga** (0–1 morte em 600 sessões, a mais velha com 20 h), 110 sem nenhuma, 125 no limite (0 a 1,2 %, a mais velha com 23,9 h); acima disso a conta não fecha no plano grátis do Cloudflare. As frases do CLAUDE.md, do `wrangler.jsonc` e do módulo dizem agora o que foi medido, e quem conta é todo mundo que ligou a opção, inclusive quem usa o app todo dia.
- **Há um teste que reprova se a varredura deixar de usar a fatia** (antes só a função isolada era testada, e trocar a chamada não reprovava nada).
- **O 403 do Waze numa sessão com menos de 20 h não apaga mais a entrada** (nem gasta a ida de confirmação): um 403 de alguns segundos tiraria do «Manter conectado» quem está viva, em silêncio. Medido num Worker de verdade (workerd): 10 entradas apagadas com as 10 sessões válidas. A capacidade com muita entrada e saída é menor que a parada (a redação diz).
- **A Ajuda diz o prazo verdadeiro com o «Manter conectado» ligado** (R26-4-02): a chave vale 14 dias desde a última abertura e a sessão que ela renova fica guardada mais 21 dias depois da última renovação (até ~35 dias no servidor), nos 4 idiomas.
- **O teste da recusa automática** com duas ou três abas espera o perfil de CADA aba.
- **Textos**: «os cookies do Waze duram ~28 dias» saiu do CLAUDE.md, do README, do código e do aviso do diagnóstico (o medido é: o VALOR do cookie morre em ~24–26 h sem renovação); o README diz que `MANTER_DESLIGADO=1` (e só `1`) desliga a varredura na VM; o CLAUDE.md diz que a região `world` é recusada com 400 e que o `wrangler.jsonc` tem o Cron.

## v2026.10.17-02

Rodada 25 da auditoria (a de fechamento: oito auditores, a versão que está no ar, com o «Manter conectado» e o lote 28). Nada muda de aparência no uso normal; cada conserto tem teste que reprova quando ele é desfeito.

### Corrigido

**«Manter conectado»**
- **A varredura agora cobre TODAS as pessoas que ligaram a opção.** Antes, cada rodada sorteava 15 entradas, e com mais de ~15 pessoas algumas sessões passavam de 24 h sem ser renovadas (medido por simulação do Cron de 30 min por 8 dias: com 100 pessoas, 9 % delas; com 125, 23 %). Agora cada rodada olha uma fatia fixa, escolhida pela chave e pela hora: com 125 pessoas, 0 % passam de 24 h (o maior intervalo medido foi 12,5 h). Acima de ~125 pessoas a conta não fecha no plano grátis do Cloudflare (a saída é o plano pago).
- **Uma falha passageira do KV deixa de desligar o interruptor.** O servidor agora responde «não sei» em vez de «desligado», e o app só segue uma resposta de verdade.
- **Um bloqueio da borda do Cloudflare (403 em HTML) não apaga mais a renovação de ninguém.** Só o 403 com a resposta do próprio Waze conta como «sessão morta».
- **Só o perfil da região da fila liga ou desliga a opção** (a pergunta a outro servidor gastava uma escrita de KV sem motivo).
- **Tocar em «Sair» com o perfil ainda a caminho não deixa mais a entrada do servidor para trás.**
- **A Ajuda e o aviso do «Sair» que não chegou ao servidor agora dizem a verdade:** a chave do «Manter conectado» vale até 14 dias depois da última vez que você abriu o app, e para encerrar na hora é preciso sair também no WME.
- **O interruptor confere a sessão quando o servidor responde 401**, como as outras rotas.

**Telas**
- **Os Filtros abrem a aba nova no topo também com zoom de 300–500 %** (a aba nova abria rolada, com as abas fora da tela).
- **Presença:** o «Tentar de novo» em série para se o perfil some no meio, o botão não fica desenhado enquanto a série corre, a mensagem de outra pessoa com uma conversa aberta é dita ao leitor de tela, e a frase «N mensagens novas» sai da região depois que você lê.

**Fila de saída**
- O 401 de uma decisão que já estava na fila volta a ser anotado, e a decisão não sai duas vezes quando o perfil chega com ela no ar (regressões do lote 28).

### Documentação
- CLAUDE.md ganhou a seção do «Manter conectado» (o desenho, a exceção à regra do free tier e à garantia «Secret + banco = nada», a capacidade), o README conta as escritas novas no KV e as variáveis da VM, e o `wrangler.jsonc` diz os números certos.

## v2026.10.17-01

Vigésima quarta rodada da auditoria (lote 28). Nada muda de aparência no uso normal; cada conserto tem teste que reprova quando ele é desfeito.

### Corrigido

**A fila de saída e o aparelho que não guarda dados**
- **Aparelho que lê mas não grava** (navegação privada, armazenamento cheio ou bloqueado) tem agora UMA estrutura só para as decisões que já saíram da fila: a mesma decisão não vai duas vezes ao Waze, o placar não conta em dobro, e a troca de conta, o Histórico, o offline e o diagnóstico seguem a mesma regra.
- **O diagnóstico** abre arquivos com BOM, não imprime mais `undefined`, e diz quantas decisões o aparelho não deixou tirar da fila.

**Ordenar por distância**
- **"Perto de casa/trabalho/de mim" põe no 1º card o pedido mais perto da fila INTEIRA**, não da primeira página: a troca espera as páginas chegarem e só acontece com a tela livre.
- **Abrindo o app com casa ou trabalho salvos, a fila espera o perfil** (até 4 s) antes de ordenar; o número de «Restam» segue o que a fila tem de verdade enquanto isso.

**Sem rede e service worker**
- **Uma resposta lenta do cache do aparelho não vira mais "sem rede"**: cada etapa do service worker tem teto próprio, e a falha 5xx da borda também espera a cópia guardada.

**Telas**
- **Reduzir movimento:** o card sai e o próximo assume no mesmo quadro (antes levava ~350 ms). A entrada mantém os 350 ms que seguram o toque duplo.
- **Filtros com zoom de 300–500%:** o formulário deixa de ser uma segunda área rolante.
- **Títulos de diálogo longos** ("Cole os cookies", "Conectar outro aparelho", "Entrar com um código") quebram a linha em vez de passar da borda.
- **Presença:** a mensagem que chega com a conversa fechada é dita ao leitor de tela, e o "Tentar de novo" manda uma por vez.

### Segurança e limpeza
- **`world` como região é recusado** (400) em vez de ser trocado por `na`; a migração `regiao-world` saiu.
- **As migrações `saida-sem-marca` e `fila-guardada-desde` cumpriram o prazo e saíram.**
- O servidor trata mapas por id de foto sem protótipo, e o `waze-probe --get` não leva o Cookie nem o CSRF do dono para fora do waze.com.

## v2026.10.16-01

**«Manter conectado»: a sessão não cai mais por ficar mais de um dia sem abrir o app.**

O Waze invalida o valor do cookie cerca de 24 h depois da última renovação (medido com as duas contas: o cookie sem uso morreu entre 24 e 26 h; o usado a cada 12 h seguiu vivo). Quem passava mais de um dia sem abrir o app tinha de entrar de novo. Não é defeito de nenhuma versão: a de 25/09 e a de 15/10 se comportam igual.

### Novo

- **O servidor renova sozinho o cookie de quem deixa a opção ligada**, a cada 30 minutos, com espaçamento aleatório entre as chamadas ao Waze e no máximo 6 sessões por rodada. A opção está em Preferências e **vem ligada**. Funciona no Android e no iPhone.
- **Quem desliga, ou sai do app, tem a cópia apagada na hora.** Sem renovação, o prazo volta a ser o do Waze (~24 h).
- **A Ajuda diz, nos 4 idiomas, o que isso muda na privacidade:** com a opção ligada, o servidor guarda uma cópia do cookie que ele mesmo decifra, e por até 14 dias.
- O diagnóstico do modo dev passa a mostrar se a opção está ligada e se o servidor a tem.

### Também

- A produção volta ao código da v2026.10.15-03, com este recurso por cima (o #275 foi só um teste de comparação).

## v2026.10.15-03

Vigésima terceira rodada da auditoria. A v2026.10.15-02 foi conferida em produção com as duas contas (os 13 arquivos que o app carrega iguais, byte a byte, aos mesclados; 189 verificações, nenhuma falha) e oito auditores revisaram o app de novo. Nenhum achado era grave no uso normal. Os mais sérios só aparecem quando o aparelho recusa guardar dados: nesse caso o app podia reenviar a mesma decisão ao Waze em laço, ou travar a aba ao abrir. E, em janelas de zoom muito baixas do navegador (400% num computador), os Filtros ficavam sem "Aplicar" e "Cancelar".

Cada conserto tem um teste que reprova quando ele é desfeito. Nada muda de aparência no uso normal.

### Corrigido

**A fila, as contas e o aparelho que não guarda dados**
- **Se o aparelho deixa de guardar dados com decisões já esperando envio, o app não reenvia mais a mesma decisão ao Waze nem soma de novo no Histórico.** Antes, a decisão que já tinha saído era relida da fila e mandada outra vez, sem parar (dezenas de envios em meio minuto para três pedidos) enquanto o aparelho recusasse a gravação.
- **E a aba não trava mais ao abrir** quando a fila guardada tem decisões de outra conta ou sem dono e o aparelho não deixa limpá-las.
- **Ao trocar de conta num aparelho que lê mas não guarda, a conta nova começa do zero** (antes herdava o placar, o "↑ guarda o pedido" e o Desfazer desligado da anterior).
- **Contadores guardados como texto (um "9" virando "91")** não estragam mais as conquistas nem a contagem de reincidência do autor.

**O zoom do navegador e o contraste alto**
- **Os Filtros mostram "Aplicar" e "Cancelar" também com o navegador a 300%, 400% ou 500% de zoom em telas largas** (1440×900 a 400%, 1280×720 a 300%, e as janelas bem baixas e largas). A versão anterior prometia isso e ainda deixava essas janelas sem os botões.
- **A moldura do QR do pareamento não passa mais da borda do cartão** nas telas estreitas, antes de o QR aparecer.
- **Os tipos de pedido dos Filtros quebram de linha com texto grande** em vez de passar da borda do cartão.
- **No modo de contraste alto do sistema,** os marcadores do mapa se distinguem por forma e preenchimento (e não só por cor), as mensagens da conversa ganham borda, e a foto e o mapa ampliados têm fundo opaco.
- **A escala do mapa ampliado respeita a área segura do iPhone.**
- **Leitores de tela passam a ouvir a condição da conquista** que você selecionou.

**A conversa e a presença**
- **O "Hoje/Ontem" da conversa e a hora das mensagens usam a hora do Waze corrigida pelo relógio do aparelho,** então um relógio adiantado ou atrasado não troca mais o separador do dia.
- **Duas mensagens iguais seguidas ("ok", "ok") voltam a ser anunciadas pelo leitor de tela.**

**O offline e o service worker**
- **Girar o aparelho com sinal e perder o sinal depois não deixa mais o mapa de alguns pedidos sem tiles:** a preparação guarda os tiles para a faixa de larguras do card, não só para a de agora (cerca de 2% a mais de tiles em retrato e 9% em paisagem).
- **Se o armazenamento do navegador deixar de responder, o service worker não prende mais o mapa nem a ativação:** toda espera dele tem teto de 1,5 s e o navegador vai à rede.
- **A linha "Pronto" do offline em francês diz "0 demande" (e não "0 demandes").**

**Dentro de casa** (não muda o que você vê): os espaços de largura fixa do dicionário viraram escapes legíveis e o teste que vigia caracteres invisíveis passou a cobri-los; o servidor trata ids com nome de protótipo como dado comum; `docs/README.md` diz 44 caminhos; o `waze-probe` recusa caminhos de escrita escritos de forma disfarçada (`/Issues/./Read`).

---

## v2026.10.15-02

Vigésima quinta rodada da auditoria. A v2026.10.15-01 foi conferida em produção com as duas contas (os 13 arquivos que o app carrega iguais, byte a byte, aos mesclados; as verificações novas do lote passaram) e oito auditores revisaram o app de novo, cada um numa área. Nenhum achado era grave no uso normal. Os mais sérios: uma decisão confirmada não contava no Histórico quando o aparelho não conseguia guardar a fila de saída; os botões dos diálogos de texto grande cobriam o campo que você estava preenchendo; e o campo do código de pareamento não entendia o link quando ele entrava por outro caminho que não o colar. O resto são pontas soltas dos consertos anteriores.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**A fila, as contas e o campo do código**
- **Se o aparelho não deixa o app guardar dados (modo restrito do navegador ou armazenamento cheio), o que você decide continua entrando no Histórico, nas conquistas e na contagem de reincidência do autor.** Antes, a decisão confirmada pelo Waze era lida como "feita por outra aba": o placar subia, mas o Histórico ficava em 0, a "Mão firme" não andava e o aviso de consequência não aparecia. E se a decisão não podia sair por falta de sinal, o app a dava por guardada numa fila que não existia e ela se perdia sem aviso. Agora o pedido volta ao card e o app avisa.
- **Ao trocar de conta no mesmo navegador restrito, a conta nova começa do zero.** Antes ela herdava o placar, o "↑ guarda o pedido" ligado e o Desfazer desligado da conta anterior.
- **No campo do código de pareamento, o link do "Copiar link" funciona também quando entra por outros caminhos além do colar** (a sugestão do teclado do celular, arrastar e soltar, texto inserido), e uma frase com o código dentro vira o código. Antes, esses caminhos transformavam o link em um "código" errado (as primeiras letras do endereço) e diziam "Código inválido ou expirado" com o link ainda valendo.
- **O Resumo do mês, o aviso do Desfazer e as conquistas não somam mais um contador estragado do Histórico como texto** (um "7" guardado como texto virava "072" na imagem do resumo).

**Texto grande e telas pequenas**
- **O campo do código, a caixa de "Colar cookies" e o link "Waze Map Editor" do "Sair" não ficam mais escondidos atrás dos botões.** Com o texto do sistema aumentado (ou o teclado aberto), esses itens podiam parar inteiros atrás de "Cancelar" e "Entrar"/"Confirmar". Agora o diálogo deixa folga embaixo, e o item focado fica visível.
- **Os Filtros mostram "Aplicar" e "Cancelar" também com o zoom do navegador em 400% ou 500%.** Num computador com a janela em 1280×800 e o zoom em 400%, o rodapé dos Filtros saía da janela e nada rolava.
- **O cabeçalho "Lidos / Rejeitados" do Histórico não é mais cortado com o texto grande** (virava "idos"): se não cabe numa linha, vai para duas, sempre à direita. Os títulos ("Treino concluído", "Sair?") e os textos ao lado dos interruptores também não passam mais do cartão.
- **Em francês, o botão do resumo do mês não deixa mais ": octobre" sozinho no começo da linha.**

**Modo dev, diagnóstico e tempo real**
- **O botão flutuante do modo dev (a câmera), se você o segura sem arrastar enquanto os avisos somem, volta ao lugar de sempre quando solta** (ficava no alto).
- **Um segundo arquivo de diagnóstico baixado na mesma abertura não conta de novo as repetições de falha que o primeiro já tinha levado.**
- **No diário do tempo real, "religou" só aparece quando a conexão provou que serve** (antes aparecia junto de uma queda logo em seguida).

### Documentação e ferramentas
- **A ferramenta de sondagem do Waze (`waze-probe`) recusa também o caminho de "guardar o pedido" (a estrela)**, e um teste novo deriva a lista de caminhos que escrevem a partir dos que o servidor usa, para a garantia não se perder quando surgir um caminho novo.
- **`docs/waze-api.md` conta os 44 caminhos da tabela** (dizia 42), e um teste confere a frase contra a tabela. O CLAUDE.md e a árvore do `index.src.html` também foram acertados (7 pulos só do Chromium no teste de layout; 41 testes e 3 ferramentas leem o HTML).
- **O teste da seção "9p" do "Disponível offline" não oscila mais quando a máquina está carregada:** ele espera os fatos (a preparação terminar, a rede cair) em vez de prazos.

### Correções ao que a versão anterior dizia
- O nome em hebraico ou árabe na imagem do resumo do mês, quando mistura palavras com número ou colchete (por exemplo «مرحبا (IL)»), **continua na ordem antiga no motor do Safari (WebKit)**, que também é o dos navegadores do iPhone; no Chrome e no Edge está certo. A versão anterior dizia só que "alguns navegadores" mostravam como antes.
- O Galaxy Fold a partir de 1,8× segue sem a fileira de botões dos diálogos inteira à vista, e o botão "Entendi" do "Como funciona" lado a lado, no SE com o texto 15% maior em espanhol e no celular deitado, ainda pode ficar abaixo do corte: isso depende de uma decisão do dono do projeto.

---

## v2026.10.15-01

Vigésima quarta rodada da auditoria. Depois da v2026.10.14-04, conferida em produção com duas contas (175 verificações, nenhuma falha do app), oito auditores revisaram o app de novo, cada um numa área; um deles usou o app de ponta a ponta, nos dois motores de navegador. Nenhum achado era grave no uso normal. Os mais sérios: com "Reduzir movimento" ligado o card parado ficava tremendo sem parar; no Galaxy Fold com o texto do celular a partir de 1,8× o "Aplicar" dos Filtros ficava fora da tela (um defeito que a versão anterior trouxe); no modo de contraste alto do Windows os interruptores sumiam; e o "Rejeitar sozinho" que esperava a vez de outra aba atravessava a troca de conta. O resto são pontas soltas dos consertos anteriores.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**O card com "Reduzir movimento" ligado**
- **Com "Reduzir movimento" ligado no sistema, o card não treme mais.** Antes, em alguns celulares com o texto do sistema aumentado, e também em janelas baixas de computador, o card parado ficava tremendo sem parar: a barra ✕ ↑ ✓ saltava de lugar dezenas de vezes por segundo, chegava a sair da tela em até metade dos quadros e o aparelho ficava trabalhando sem parar — justo para quem pediu menos movimento. Nos testes automáticos o defeito apareceu tanto no motor do Chrome quanto no do Safari (o mesmo que os navegadores do iPhone usam); no iPhone de verdade ainda não foi conferido. Agora o card e o placar ficam parados, com a barra no lugar, igual a quem não pediu menos movimento.

**A fila, as contas e o teclado**
- **A tecla z (Desfazer) funciona também com o teclado em hebraico, russo, grego e outros alfabetos que não são o latino** — no card, na foto ampliada e no mapa ampliado; o Ctrl/⌘+Z também. Antes, só o teclado latino desfazia, apesar de a Ajuda dizer "z desfaz". Quem usa o teclado francês (AZERTY) ou alemão (QWERTZ) continua apertando a tecla que tem o Z desenhado.
- **Com o navegador bloqueando todos os cookies, o app não acha mais que você saiu quando ele só não consegue ler o aparelho.** Nesse modo a sua sessão fica só na memória da aba, e, ao voltar para a aba, o app concluía que você tinha dado "Sair" em outra aba: encerrava a sessão, ou deixava a lista de quem está online parada. Também devolvia ao padrão as preferências daquela sessão (o "Ver quem está no app" desligado voltava a ligar). Agora, com o aparelho ilegível, o app não conclui nada por ele; o "Sair" de verdade, com o aparelho legível e vazio, segue encerrando a aba.
- **O link do "Copiar link" colado no campo do código agora entra.** Antes o campo trocava o link por um código errado (as primeiras letras do endereço do app) e dizia "Código inválido ou expirado", com o link ainda valendo. Agora o app reconhece o link e entra com ele; se ele já venceu (5 minutos) ou foi usado, aí sim diz que é inválido. Colar uma mensagem com o código e o endereço do app juntos também entra com o código certo.
- **O "Rejeitar sozinho os próximos deste autor" não esconde mais os pedidos de quem entrou.** Com o app aberto em duas abas, se uma aba esperava a vez de rejeitar e a conta mudava (a sessão renovada com outra conta, ou outro login), os pedidos dessa espera ficavam fora da fila da conta nova — a tela dizia "Tudo limpo!" com pedidos pendentes — até a outra aba terminar. Agora esses pedidos aparecem na hora e nada é rejeitado no nome de quem entrou; sair do app também encerra essa espera.
- **Essa espera pela vez agora tem limite de 3 minutos.** Se a outra aba travar com a vez na mão (rede que não responde, aba congelada), o "Rejeitar sozinho" desiste sem rejeitar nada e os pedidos voltam como cards pra você decidir.

**A foto ampliada e as escritas**
- **Depois de sair e entrar de novo, o nome do local, na foto ampliada, não fica mais travado** esperando a resposta de uma exclusão de foto de quem tinha saído. O "Aprovar", ou a exclusão de outra foto do mesmo local, continuam esperando essa resposta antes de seguir: o Waze troca a lista de fotos do local inteira.
- **Se a sessão cai e você entra de novo à mão** (colando o cookies.txt, com o código de pareamento ou pelo link), **o "Aprovar", a lixeira e o nome do local, na foto ampliada, não nascem mais travados** esperando o que a sessão anterior deixou no ar. Quando o app renova o acesso sozinho pela extensão nada muda.
- **Arrastar o mouse sobre a parte preta da foto ampliada não fecha mais a foto;** o clique parado no fundo continua fechando; no celular nada muda.
- **Tirar um espaço sobrando no começo ou no fim do nome do local agora conta como correção** (antes o ✓ ficava desabilitado e o Enter saía sem salvar). O campo que você não mexeu continua sem gravar, e o Desfazer devolve o nome como o Waze tinha.
- **No iPhone deitado, com a tela recortada (notch ou ilha), os botões da foto e do mapa ampliados não ficam mais sob o recorte.** Em telas sem recorte nada muda de lugar. (Medido com o recorte simulado; não conferido num iPhone de verdade.)

**A conversa**
- **Uma mensagem que você já viu não volta a aparecer como "1 mensagem nova".** Com sinal ruim, a confirmação de leitura de uma mensagem anterior podia chegar atrasada, depois de você ver a seguinte e a confirmação dela falhar, e apagava o lembrete de marcar a seguinte como lida. Fechada a conversa, nada a marcava: o Waze seguia contando a mensagem como não lida, quem a mandou não via "Lida", e o aviso na pílula voltava a dizer "1 mensagem nova" de algo que você já tinha visto. Agora a confirmação atrasada só desfaz o que ela cobre.
- **Se a conexão das mensagens ao vivo é cortada logo depois de abrir, o app não tenta de novo a cada segundo.** Se alguma coisa no caminho (uma rede, um limite do servidor) fechava essa conexão assim que ela abria, o app tentava abrir outra a cada 1 segundo, sem parar, com a tela à vista, gastando bateria e dados do celular. Agora ele espera mais a cada tentativa (2 s, 5 s, 15 s… até 1 minuto) e só volta ao ritmo normal quando a conexão se mantém aberta por 1 minuto. No uso normal nada muda, e isso nunca passou pelo nosso servidor.
- **O campo de escrever e o botão Enviar da conversa ficam à vista em celular deitado, com o teclado aberto ou com o texto aumentado.** Antes, a folha da conversa tinha sempre 70% da altura da tela, e em tela baixa o campo e o Enviar caíam por baixo dela (celular de 360 px de altura deitado com o teclado aberto, ou o texto do celular em 2×). Agora, quando 70% não basta, a folha usa a altura toda disponível. Onde o campo já cabia, a tela é a mesma de antes. Numa janela de só 160 px (celular deitado de 320 px de altura com o teclado aberto) ainda faltam 18 px: esse caso pede uma folha mais compacta.
- **O número da pílula de "quem está no app" não cobre mais o desenho do balão de mensagem quando o texto do celular está aumentado.** Antes, com o texto em 1,5× ou 2×, o número tapava de 57% a 73% do balão e só a cor dizia que havia mensagem; agora ele fica em cima do ícone e cobre no máximo 23%. Com o texto normal, nada mudou.
- **A folha do pedido que um colega mandou pela conversa mostra o nome e o ↗ sem rolar em celular deitado.** Antes, a foto de 150 px empurrava o nome e o ↗ para baixo da tela (celular de 320 px de altura, ou de 375 px com o texto em 1,5×). Agora, só nessas telas baixas (até 414 px de altura), a foto encolhe, até 72 px; nas outras telas nada mudou. O endereço ainda pede rolagem nas telas baixas, e com o texto em 2× num celular de 320 px de altura a folha ainda abre sem o nome.

**O resumo do mês e o Histórico**
- **No resumo do mês, o seu nome em hebraico ou árabe sai na ordem certa na imagem que você compartilha.** Antes, um nome com pontuação ou número (como «مرحبا (IL)») saía na imagem com as partes trocadas, embora na tela já aparecesse certo. Nomes escritos da esquerda pra direita não mudam um pixel. Em nomes que misturam alfabetos e têm colchetes, alguns navegadores ainda os mostram como antes.
- **O resumo do mês não deixa mais o seu nome e os números do mês guardados no app, escondidos, depois de você fechá-lo ou de sair da conta.** Antes, o texto que descreve a imagem ficava na página até ela ser recarregada.
- **O botão do resumo diz o que a folha oferece.** No computador, onde só dá para baixar a imagem, ele agora diz "Ver meu resumo de outubro" em vez de "Compartilhar meu resumo de outubro".
- **A aba Histórico diz a quem usa leitor de tela o que cada número é.** Antes, o leitor lia "Hoje 12 · 3" sem dizer qual era o lido e qual o rejeitado (só a cor separava os dois); agora lê "Hoje 12 lidos, 3 rejeitados". Na tela, nada muda.
- **Conquistas guardadas num formato estranho (por exemplo, editado à mão) não voltam mais a "novas" toda vez que o app abre.**
- **Contagens estragadas no aparelho (por exemplo, editadas à mão) não aparecem mais como "NaN" ou texto.** O placar e a aba Histórico mostravam "Lidos NaN", "0x · 07" e "faltam NaN pra …" (e um campo com HTML virava um pedaço da tela) quando o número guardado era um texto; o contador de países e estados que alimenta as conquistas Viajante e Andarilho também se corrompia. Agora o que não é número vale 0, e o que já era número continua igual.

**As telas com o texto do celular aumentado e o contraste alto**
- **O aviso "Sua sessão vence em N dias" não empurra mais os botões ✕ ↑ ✓ para fora da tela.** Com o texto do celular em 1,5× num celular de 360×740, quando o aviso aparecia (ou sumia) os botões passavam da janela até o próximo card; agora o placar se ajusta na hora.
- **Nos Filtros, o "Aplicar" e o "Cancelar" voltam a ficar à vista, ao alcance do toque, com o texto do celular muito grande.** A versão anterior prometia isso e falhava neste caso. Antes, no Galaxy Fold fechado a partir de 1,8× (e em celulares de 320 px a partir de 1,8–1,9×), o rodapé dos Filtros saía da tela e nada rolava: não havia como aplicar um filtro. Agora, só nessas janelas pequenas, o cartão dos Filtros passa a rolar e os dois botões ficam presos no fim dele, sempre visíveis; o Tab continua parando acima deles. Onde o diálogo já cabia, nada mudou: 1.012 capturas conferidas pixel a pixel, nenhum pixel diferente.
- **Nos diálogos em que os botões ficam um embaixo do outro (colar cookies, "Sair", "Entrar com um código", "Marcar em lote" e "Como funciona"), o botão que confirma não cai mais fora do diálogo.** Antes, com o texto grande o botão de baixo ficava abaixo do corte do cartão, sem nada que mostrasse que o diálogo rolava — inclusive o "Entendi" do "Como funciona", que abre no primeiro acesso. Agora, quando o diálogo precisa rolar, a fileira de botões fica presa no fim do cartão e o conteúdo rola por cima. O mesmo vale para o "Ir para a fila" do fim do treino e para o "Entendi" do "Acesso restrito". Com o texto normal, ou quando o diálogo cabe inteiro, nada muda.
- **Nos diálogos de duas linhas (colar cookies, "Sair" e "Marcar em lote"), o segundo botão não fica mais recuado** em navegadores sem suporte a `@container` (WebViews antigas do Android) quando o texto está grande: o vão entre os botões passou a ser do `gap`, e não de uma margem que só era zerada com o suporte.
- **Nas Conquistas, a célula "nova" ou "selecionada" mostra o anel de foco quando você navega pelo teclado.** Antes, o contorno do estado escondia o anel e a célula focada ficava igual à sem foco.
- **A vitrine de patente e conquistas (aba Histórico) acompanha o texto aumentado do celular.** Antes, as letras dela eram de tamanho fixo e, onde o navegador as aumenta, o nome da patente se sobrepunha ao total de pedidos tratados (a partir de 1,5× no Pixel de 412 px, 1,3× no Galaxy Fold, 1,8× nos de 412–430 px). Agora o texto cresce junto, o cartão "Sua patente" passa a empilhar e a grade de conquistas usa menos colunas quando o texto cresce; nas telas mais estreitas (por exemplo o Galaxy Fold a partir de 1,15×) o ícone da patente vai pra cima do nome, a escada de patentes mostra o nome em cima e a pontuação embaixo, e o título "Conquistas" quebra a linha. Com o texto normal, nada muda.
- **Na Ajuda, as palavras da tabela de gestos (Rejeitar, Pular, Lido) quebram dentro do ladrilho** com o texto aumentado, em vez de passar da borda (e, em espanhol, no Galaxy Fold mesmo com o texto normal), e o seletor de idioma da Ajuda não sai mais pela direita do cartão. No pareamento ("Conectar outro aparelho") o rótulo dos botões também fica dentro do botão.
- **No "Acesso restrito", o título, a primeira frase, o nome do seu perfil e o botão "Entendi" ficam dentro do cartão** no Galaxy Fold com o texto aumentado (antes "Restricted access" virava "Restricte…" e o nome passava da caixa).
- **Com o modo de contraste alto do sistema (o "tema de contraste" do Windows), os interruptores, a aba selecionada, a barra de progresso da patente, as células de conquista, os botões, os cartões dos diálogos e os avisos voltam a aparecer.** Antes, os interruptores das Preferências ficavam sem trilho nem botão (não dava para ver se estavam ligados), a aba selecionada se confundia com as outras, a barra de progresso sumia, vários botões viravam texto solto e os avisos passavam por cima dos botões do card.

**Disponível offline e diagnóstico**
- **O app não fica mais preso quando o armazenamento do aparelho para de responder.** Antes, se o navegador deixasse de responder à leitura do que o app guarda (às vezes acontece, sobretudo no iPhone), o primeiro pedido podia demorar mais de 5 segundos para aparecer, ou nem aparecer; e, reabrindo sem internet, o aviso de falha só saía depois do dobro do tempo. Agora o app espera no máximo meio segundo pelo que estava guardado, mostra o primeiro pedido, e deixa a leitura terminar por conta própria (se ela chegar depois, a foto que ficou sem cópia guardada é refeita).
- **O "Disponível offline" não fica mais "preparando" para sempre quando o navegador trava na hora de guardar o mapa ou os pedidos.** A preparação desiste depois de 30 segundos, mostra "Faltou parte" e tenta de novo em um minuto; nunca diz "Pronto" sem o mapa. Se for o sinal fraco (e não o aparelho) que trava o download, nada muda: segue contando como falta de sinal.
- **O "Disponível offline" não dá mais o mapa por guardado quando o sinal entrega só o começo da resposta.** Antes, a conferência de sinal olhava só o início da resposta do servidor de mapas: com o sinal cortando no meio, o app achava que o sinal estava bom, dava os mapas por conferidos e terminava com "Pronto — N pedidos no aparelho" sem nenhum mapa guardado. Agora ele lê a resposta inteira, e a preparação fica em "Faltou parte" até o sinal firmar.
- **O relatório de diagnóstico sai mesmo quando a base do navegador não responde, e o interruptor do modo dev desliga.** Antes o botão ficava em "Juntando tudo…" por mais de um minuto, e a caixa do modo dev desmarcava mas o modo seguia ligado. Agora o relatório sai dentro de 10 segundos dizendo qual leitura não chegou, e o interruptor desliga em até 5.
- **Ler o relatório (ou desligar o modo dev) não recria mais a base do diagnóstico que outra aba acabou de apagar** ao sair do app ou ao desligar o modo dev: ela ficava de volta no aparelho, sem dado mas com o nome.
- **O relatório de diagnóstico traz o tamanho do texto do celular** e a triagem diz "texto ×1,5" (por exemplo); a remontagem da tela passa a usar a letra do aparelho de quem mandou, em vez de sempre a de tamanho normal. Há também um alerta novo, "a barra ✕ ↑ ✓ está cortada ou fora da janela", para o texto aumentado demais num celular pequeno (o Galaxy Fold a 2×, por exemplo).
- **As últimas repetições de uma mesma falha entram no relatório.** Antes, até dez minutos de repetições (seis passadas da preparação com o cache que não grava deixavam só três linhas) ficavam de fora do arquivo.
- **O botão do modo dev (a câmera) deixa de ficar embaixo dos avisos.** Com dois ou mais avisos na tela (ou um aviso de duas linhas com o texto maior), os avisos engoliam o toque no botão de baixo; agora ele sobe junto com a pilha de avisos e desce de volta quando eles saem, sem trocar de canto por causa deles.
- **A triagem do "Disponível offline" cita a leitura que falhou na reabertura sem internet** e deixa de apontar "a fila guardada é de outra aba" numa aba que nem chegou a ler a base. O resumo do diagnóstico também explica quando a conexão do tempo real é cortada logo depois de abrir ("fim curto"): é o caminho cortando a conexão, e não o app tropeçando.

**O servidor e os filtros**
- **Se o nome de quem mandou o pedido ou a foto vier só com espaços ou com caracteres invisíveis, o app mostra o número da pessoa** em vez de "(desconhecido)" no card, de um nome em branco na lista de autores que se repetem ou de um texto sem sentido na foto ampliada. O Waze não manda nomes assim; é o app dizendo o que aceita como nome.
- **Um filtro de categoria salvo com mais de uma categoria fica só com a primeira,** que é a que os Filtros sempre mostraram. Antes, a busca usava todas e a tela mostrava uma só. (Só acontece com os dados do navegador editados à mão.)
- **Um filtro de estado que não existe na lista do país é descartado quando você abre os Filtros, e a fila é refeita sem ele.** Antes, a busca seguia com o estado inexistente: a fila vinha vazia ("Tudo limpo!") e os Filtros mostravam "Todos os estados". (Também só com dados editados à mão. A primeira busca da sessão ainda sai com o estado, porque a lista de estados só chega quando você abre os Filtros; se a lista vier vazia, o app não apaga a sua escolha.)

### Documentação
- **As árvores de arquivos do README e do CLAUDE.md, e a lista de caminhos da API do Waze que o app usa, voltaram a ser as do repositório.** Faltavam as ferramentas de diagnóstico e de geração dos arquivos, o ícone recortável e a pasta do CI (e, no README, a extensão, as pastas de ferramentas e de testes); o app usa 7 caminhos da API do Waze, e não 6. Um teste novo reprova quando elas divergem.
- **O código-fonte não guarda mais caracteres invisíveis escritos crus** (marcas de direção do hebraico e do árabe, espaço de largura zero, hífen suave): 12 linhas do código e dos testes passaram a usar o escape visível, e um teste novo reprova quando um deles volta. Não muda nada na tela.

### Correções ao que a versão anterior dizia
- A pílula da foto ampliada ("2 / 3 · nome · há 2 meses") encolhe um pouco **antes** quando o nome é curto ou o autor tem uma letra só (22–32 px mais estreita em 50 de 160 combinações medidas a 1×), em vez de "não mudar nada a 1×"; nenhum ✕ ficou coberto, a 1× ou com o texto aumentado.
- O botão ↑ tem **pelo menos** 44 px de largura (a 1× o menor tem 48 px), em vez de "sempre 44 px".
- "Depois de sair, o Aprovar, a lixeira e o nome do local não ficam mais travados" só ficou inteiramente verdade agora (acima: a pílula do nome e o login à mão depois da queda).
- Os nomes do placar em duas fileiras ainda se sobrepõem no **treino** a partir de 1,3× e fora do treino a 2× nos celulares de 360 a 412 px; e o Galaxy Fold a 2× segue com a barra ✕ ↑ ✓ além do cartão. Continuam com o dono do projeto.

---

## v2026.10.14-04

Vigésima terceira rodada da auditoria. Depois da v2026.10.14-03, conferida em produção com duas contas (171 verificações; as duas falhas foram do roteiro, uma corrida do próprio Waze), oito auditores revisaram o app de novo, cada um numa área. Nenhum achado era grave no uso normal. Os mais sérios eram do próprio lote anterior: a recusa automática de autor que, na espera entre abas, atravessava o "Sair" e a troca de conta, e os botões dos diálogos que saíam da caixa com o texto do sistema aumentado.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**A fila, as contas e o teclado**
- **Segurar o Enter num botão agora faz a ação uma vez só, em qualquer botão do app.** Antes, só os botões ✕ ↑ ✓ do card eram protegidos: segurar o Enter no ↻, no "Verificar novamente", no "Tentar de novo" ou no "Entrar" do código de pareamento mandava dezenas de pedidos ao servidor em poucos segundos; no ⓘ e nos Filtros o diálogo abria e fechava sem parar; e, na foto ampliada, segurar o Enter no "Aprovar" mandava a aprovação na hora, sem a janela do Desfazer. Onde segurar é andar (aproximar e afastar o mapa, passar as fotos) continua repetindo.
- **Com o app aberto em duas abas, sair ou trocar de conta enquanto uma delas espera a vez da recusa automática de autor não rejeita mais, nem devolve à tela, os pedidos da conta anterior.** Antes, os pedidos de quem saiu voltavam para a tela de entrada ou eram rejeitados com a conta de quem entrou; e atualizar a fila (↻) nessa espera fazia os mesmos pedidos serem rejeitados duas vezes. Se a sessão só for renovada com a mesma conta, a rejeição segue normalmente.
- **Depois de sair, o "Aprovar", a lixeira e o nome do local, na foto ampliada, não ficam mais travados** esperando a resposta de quem tinha saído (até 45 segundos).
- **Um pedido que uma conta marcou como lido (ou guardou com a ⭐) não some mais da fila de outra conta quando o app é renovado entrando com ela.** O pedido segue pendente para quem entrou.
- **Se o histórico guardado no aparelho estiver estragado (por exemplo, editado à mão), o app o ignora** em vez de parar de registrar os pedidos tratados, a reincidência dos autores e as conquistas.
- **O aviso "Os N pedidos não foram rejeitados" agora diz o motivo certo:** "porque o app foi para o segundo plano". Antes dizia "porque você saiu do app", que se confundia com o botão Sair.

**As telas com o texto do celular aumentado**
- **Os botões dos diálogos deixam de sair da caixa.** Antes, a partir de 1,5× num celular de 360 a 393 px, o "Sair" (em francês o "Se déconnecter" quase sumia), o "Confirmar" do colar cookies, o "Aplicar" dos Filtros e o "Compartilhar" do resumo ficavam cortados ou fora da tela, e no Galaxy Fold a 1,3× o "Cancelar" quebrava no meio da palavra. Agora, quando os dois botões não cabem lado a lado, eles ficam um embaixo do outro (o de cancelar em cima, o da ação embaixo). Com o texto normal nada mudou (conferido pixel a pixel em 1.096 capturas no Chromium e 114 no WebKit).
- **As abas dos Filtros (Filtros, Preferências, Histórico) e o ✕ do título cabem na caixa.** A aba "Histórico" e o ✕ saíam até 64 px da caixa no Galaxy Fold; o título dos Filtros agora quebra em sílabas em vez de empurrar o ✕.
- **Os nomes do placar (Lidos, Rejeitados, Pulados, Restam) não se sobrepõem mais.** Quando não cabem em quatro colunas, o placar passa para duas fileiras, mas só se os botões ✕ ↑ ✓ continuarem ao alcance. Em celulares de 360×740 com o texto em 1,5× ainda ficam apertados.
- **O nome, a posição e a idade da foto ampliada ("2 / 3 · nome · há 2 meses") não cobrem mais o ✕ de fechar.** Se faltar espaço, primeiro o nome encurta, depois a idade.
- **O botão ↑ (pular) tem sempre 44 px de largura,** mesmo no Galaxy Fold com o texto aumentado (antes ficava com 40).
- **Nomes de autor em hebraico ou árabe na lista do Histórico, e o seu próprio nome no cabeçalho, aparecem alinhados e na ordem certa.**

**A conversa**
- **"Lida" só para o que você viu.** Em alguns casos raros (a conversa abre sem carregar o histórico e chega uma mensagem enquanto isso), o app podia marcar como lida uma mensagem que você ainda não tinha visto, e quem a mandou via "Lida" antes da hora. Agora a mensagem que não apareceu na tela fica como não lida até você abri-la. (A frase da versão anterior, "ainda não carregou", prometia só o caso em que a primeira página já tinha falhado; agora vale também enquanto ela ainda está chegando.)
- **"Sair" em outra aba.** Se você saía do app numa aba e voltava a outra que estava parada, o app ainda pedia a lista de quem está online e guardava no aparelho dados da conversa que você mandou apagar. Agora, depois do "Sair", nada disso volta.
- **Nomes em hebraico ou árabe na conversa.** O nome do local que um colega manda no pedido, e o nome de quem mandou, agora aparecem na direção certa, com a frase do app em volta intacta; em português, inglês, espanhol e francês nada muda.

**Disponível offline e diagnóstico**
- **Se o aparelho não deixar o app gravar o mapa no "Disponível offline" (por exemplo, no modo de navegação privativa de alguns navegadores), o app não diz mais "Pronto".** Antes, ele tentava, achava que era o sinal fraco, dava o mapa por guardado e dizia "Pronto — N pedidos no aparelho" com nenhum mapa guardado; sem internet, o mapa abria vazio. Agora ele para, mostra que faltou parte e tenta de novo mais tarde, sem gastar sua internet à toa. (O texto da linha ainda diz "continua sozinho quando houver sinal", que nesse caso é impreciso; uma frase nova é decisão do owner.)
- **Se a leitura dos pedidos guardados falhar no meio da preparação, o app não diz mais que ficou pronto sem ter conferido.** Ele tenta de novo na próxima vez que você usar o app, depois de um minuto.
- **Se você reabrir o app sem internet e o aparelho não conseguir ler os pedidos guardados, isso agora aparece no relatório de diagnóstico** (antes era igual a nunca ter ligado o "Disponível offline").
- **O relatório de diagnóstico diz a verdade em mais três casos:** quando não deu pra ler a janela da última preparação (em vez de "nunca preparou"), quantas vezes a mesma falha de gravação se repetiu (em vez de contar só as linhas que cabem no diário), e a seção do "Disponível offline" chega ao arquivo mesmo com o armazenamento do navegador travado (antes ela se perdia).
- **Segurar o Enter no botão do modo dev registra uma captura só.** Antes, cada repetição da tecla gravava outra captura idêntica e empurrava para fora a captura automática de erro.

**O servidor e os filtros**
- **Ao conectar outro aparelho, o código curto de 6 caracteres só é criado quando o app pede mesmo por ele;** qualquer outro pedido recebe o código longo, mais seguro.
- **Filtros salvos com valores estranhos (residenciais ou "Minha área") não ligam mais sozinhos nem deixam a tela dizendo uma coisa e a busca fazendo outra.**
- **Quando o Waze manda o autor do pedido sem nome, o card mostra o número dele em vez de "(desconhecido)".**

---

## v2026.10.14-03

Vigésima segunda rodada da auditoria. Depois da v2026.10.14-02, conferida em produção com duas contas (168 verificações, nenhuma falha do app), oito auditores revisaram o app de novo, cada um numa área. Nenhum achado era grave no uso normal; os mais sérios eram a seta do teclado segurada decidindo pedidos em série, a base do "Disponível offline" que ficava presa depois de uma gravação que falhou, e os botões ✕ ↑ ✓ que saíam da tela com o texto do sistema aumentado.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**A fila, as contas e as telas**
- **Segurar a seta (← → ↑) ou o Enter num dos botões ✕ ↑ ✓ agora decide um pedido só.** Antes, com o Desfazer desligado, segurar a seta por três segundos rejeitava uns nove pedidos que você nem chegou a ver, e rejeitar não volta. As setas que rolam a lista do card, o mapa e a foto ampliados continuam repetindo, porque ali segurar é rolar.
- **Com o texto do celular aumentado (1,3× ou mais), os botões ✕ ↑ ✓ deixam de sair da tela.** Antes, em celulares de 667 a 860 px de altura (o iPhone SE, o Galaxy S8, o iPhone 15, vários Android), a barra ficava cortada embaixo do cartão e não havia como alcançá-la. Agora a foto encolhe (até uma faixa mínima) e, se ainda faltar espaço, o texto do cartão rola por dentro. Com o texto normal nada mudou (conferido pixel a pixel em 480 capturas). Com o texto em 2× no Galaxy Fold ainda sobra um pedaço da barra fora do cartão.
- **Texto em hebraico ou árabe (nome do local, endereço, autor, motivo, comentário, mudanças propostas e conversa) agora aparece alinhado à direita e na ordem certa de leitura**, inclusive com números e parênteses no meio. Antes, "(סניף 2)" saía com os pedaços trocados e tudo ficava alinhado à esquerda.
- **Se você troca o idioma enquanto o aviso "Desfazer" está na tela, ele passa para o idioma novo na hora.** A contagem e o Desfazer seguem funcionando.
- **Depois de você sair, a resposta atrasada de uma decisão da conta anterior não mexe mais no que a conta nova está fazendo.** Antes ela podia apagar o aviso "Enviando 1…" de uma decisão ainda em andamento, deixar o ↻ trazer de volta como card o pedido que você acabara de decidir, ou apagar do diálogo do "Sair" a contagem das decisões esperando envio.
- **O QR de pareamento que você mostrou continua sendo cancelado se você recarregar o app e depois tocar em "Sair".** Antes, depois de recarregar, o código seguia valendo por até 5 minutos numa conta que já tinha saído. O código fica guardado só nesta aba, por 5 minutos, e a Ajuda (Privacidade) diz isso; ele nunca vai para o relatório do modo dev.
- **Quando o app volta do cache de voltar/avançar do navegador (Safari e Chrome do celular), ele confere o aparelho:** se você saiu em outra aba nesse meio, esta sai também, em vez de continuar mostrando a fila de quem saiu.
- **Com o app aberto em duas abas, a recusa automática de autor não manda mais cada rejeição duas vezes ao Waze.** Antes as duas abas rejeitavam os mesmos pedidos (o placar saía certo, mas as chamadas eram o dobro). Agora uma aba de cada vez cuida disso, e a outra confere só o que sobrou.
- **Se você trocar de app com um "Rejeitar os N" ainda na janela do Desfazer, o app agora avisa quando você volta** que os pedidos não foram rejeitados e que é só tocar de novo. Antes os pedidos voltavam para a fila em silêncio, com o placar zerado.
- **O "Compartilhar meu resumo do mês" não fica mais parado quando a internet conecta mas não responde.** A imagem sai sem o QR depois de uns 3 segundos, e tocar de novo enquanto ela é gerada não faz outra imagem.

**A foto ampliada e a busca**
- **Passar as fotos com o dedo (ou o mouse) duas vezes seguidas, bem rápido, não amplia mais a foto sem querer:** o segundo gesto troca de foto como o primeiro. O duplo toque de verdade continua ampliando e voltando. Clicar duas vezes com o botão direito do mouse também não amplia mais.
- **Um pedido sem localização no mapa deixa de mostrar a lixeira na foto ampliada;** antes ela aparecia e dava erro três segundos depois de tocar.
- **Se o país guardado no aparelho for um valor inválido (por exemplo um número gigante), o app volta ao Brasil** em vez de ficar em "Falha ao carregar" a cada abertura.

**A conversa**
- **Se você abre uma conversa e a mensagem anterior ainda não carregou, uma lista que chega logo depois não faz mais o app marcar como "Lida", sem ninguém ter visto, uma mensagem que só a lista conhecia.** Ela continua não lida até a conversa carregar.
- **O relatório de diagnóstico diz quantas conversas abriram sem mostrar uma mensagem que o app contava.**

**Disponível offline e diagnóstico**
- **Sair do app agora apaga na hora a fila guardada do "Disponível offline", mesmo depois de uma gravação que falhou por falta de espaço.** Antes, com o aparelho sem espaço, a base ficava "presa" até o Android ou o navegador limpar a memória: os pedidos guardados continuavam no aparelho depois do "Sair", e ligar o "Disponível offline" de novo ficava em "Faltou parte" por alguns segundos.
- **O relatório de diagnóstico não enche mais com a mesma falha de gravação repetida,** e passa a dizer "não deu pra ler a base" quando a leitura falhou, em vez de afirmar que a fila nunca foi gravada.

---

## v2026.10.14-02

Vigésima primeira rodada da auditoria. Depois da v2026.10.14-01, conferida em produção com duas contas (164 verificações, nenhuma falha do app), oito auditores revisaram o app de novo, cada um numa área. Quase tudo o que acharam eram pontas soltas dos consertos da rodada anterior; nenhum achado era grave.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**A fila, as contas e as telas**
- **O treino não abre mais enquanto um "Marcar todos" ainda está sendo enviado, mesmo depois de o seu acesso ser renovado.** Antes, o treino abria nessa hora e, ao sair dele, os pedidos que o lote tinha marcado como lidos voltavam como cards, com o "Restam" errado, e o ✕ rejeitava um pedido que já estava lido.
- **Se outra conta entra no aparelho com um "Marcar todos" da conta anterior ainda no ar, a fila da conta nova vem completa.** Antes ela aparecia vazia ("Tudo limpo!") com os pedidos pendentes dela, e só o ↻ os trazia de volta.
- **O canto da tela não fica mais em "Enviando N…" quando o app passa a duvidar de qual conta está em uso nesta aba.**
- **O diálogo do "Sair" não conta mais uma alteração de foto que já foi cancelada pela renovação do acesso.** Antes ele dizia "1 alteração de foto esperando envio será descartada" por alguns segundos, sem nada esperando.
- **Aprovar uma foto depois de um "Marcar todos" não desce mais o "Restam" duas vezes** pelo mesmo pedido.
- **Depois que seu acesso é renovado no meio de um "Marcar todos", o contador "Restam" volta a mostrar o número da fila.** Antes ele ficava em "—" até a próxima decisão.
- **Ao trocar de aba nos Filtros (Filtros, Preferências, Histórico), a aba nova abre no topo.** Antes ela herdava a rolagem da aba anterior e abria no meio.
- **Uma categoria salva com texto vazio ou com mais de 80 caracteres deixou de travar a abertura em "Falha ao carregar".** O filtro volta ao padrão.
- **Colar um link de pareamento na barra de endereço do app já aberto agora funciona:** o app recarrega, conecta a conta do link e tira o código da barra. Antes nada acontecia e o código ficava na barra.

**A conversa**
- **Quando o histórico não carrega ao reabrir a conversa (ou o app espera o perfil voltar), uma mensagem nova que chega com a conversa aberta já não faz o app marcar como "Lida" também a mensagem anterior que você nunca viu.** Ela continua como não lida até a conversa carregar.
- **O relatório de diagnóstico só registra "o lida deixou de sair" quando havia mesmo uma marcação a enviar.**

**Disponível offline e diagnóstico**
- **O relatório de diagnóstico não perde mais a comparação com o servidor quando o navegador não responde a uma leitura local.** Antes, se o navegador demorava a responder sobre os serviços do app ou o armazenamento, o relatório saía dizendo que não conseguiu conferir nenhum arquivo, mesmo com a internet boa. Agora a conferência acontece em paralelo e o relatório sai em até 10 segundos.
- **O relatório de diagnóstico diz melhor o que aconteceu com o "Disponível offline".** Ele separa o que o navegador não respondeu do que a internet não entregou, avisa quando a leitura do offline não chegou a tempo, e mostra até que horas a preparação está em pausa e por quê (servidor pediu calma, sem espaço no aparelho).
- **"Disponível offline" não diz mais "Pronto" quando a lista não foi guardada.** Se o aparelho não consegue gravar a lista de pedidos (por exemplo, por falta de espaço), a preparação termina como "Faltou parte" ou "Faltou espaço" e tenta de novo depois de uma pausa, em vez de aparecer como pronta sem estar.
- **"Disponível offline" não diz mais "Pronto" quando o servidor de mapas recusa todos os mapas.** Se todos vierem recusados (acesso negado ou endereço não encontrado) e nenhum estiver guardado, a preparação termina como "Faltou parte" e tenta de novo depois de dez minutos.
- **Sobre o servidor do mapa pedindo calma (408, 425, 429), a entrada anterior prometia mais do que o app faz:** ele não consegue ler o prazo que o servidor pede, então espera cerca de um minuto e continua sozinho no próximo uso.
- **No computador, só o botão esquerdo do mouse usa o botão de diagnóstico do modo dev.** Os botões direito e do meio deixaram de registrar uma captura e de "pegar" o botão.

**O servidor**
- **O app agora recusa, em vez de errar calado, pedidos de busca mal formados.** Um tipo de pedido desconhecido na lista de tipos, ou um "sim/não" que não seja sim/não de verdade, antes dava uma fila vazia ("Tudo limpo!") ou o filtro oposto ao escolhido; agora o servidor responde que o pedido é inválido. O que o app manda no uso normal não muda.
- **Excluir uma foto de um local sem ponto no mapa agora diz "Parâmetros incompletos"** em vez de "Não achamos este local no Waze agora", e nem chega a consultar o Waze. A foto continua voltando para a tela.
- **O país guardado no aparelho com valor inválido (negativo, zero ou texto) volta para o Brasil**, em vez de deixar a busca falhar toda vez que o app abre.
- **A área de "Minha área" que passa dos limites do globo (por exemplo, perto da linha de data) não trava mais a busca:** a caixa é limitada a ±180° de longitude e ±90° de latitude.
- **Um ponto de entrada ou saída com coordenada quebrada no pedido é ignorado,** em vez de derrubar o mapa do card.

---

## v2026.10.14-01

Vigésima rodada da auditoria. Depois da v2026.10.13-02, conferida em produção com duas contas (160 verificações, nenhuma falha do app), oito auditores revisaram o app de novo, cada um numa área. O que eles acharam foram, na maior parte, pontas soltas dos consertos da rodada anterior. Nenhum achado era grave.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**A fila, o "Sair" e os avisos**
- **Depois que seu acesso é renovado no meio de um "Marcar todos", o pedido que ainda está sendo marcado não aceita mais outra decisão.** Antes, enquanto o Waze ainda recebia o lote, o ✕ no card da frente (um dos pedidos do lote) mandava uma rejeição para um pedido que o lote estava marcando como lido, e o ✓ mandava um segundo "lido" seguido de "Já tratado por outro editor". Agora o card espera o fim do lote e diz isso ao toque.
- **O canto da tela não diz mais "Enviando 1…" por um "Marcar todos" de antes de o acesso ser renovado.** E a decisão que já voltou da tentativa sem sinal e está esperando a rede continua aparecendo como "esperando envio", em vez de sumir do canto até o lote velho responder.
- **O diálogo do "Sair" não diz mais "1 pedido esperando envio" quando nada espera.** Antes, se o seu acesso era renovado enquanto uma decisão ainda estava a caminho e a primeira tentativa falhava, o diálogo da sessão renovada contava um pedido que já tinha voltado para a fila.
- **O diálogo do "Sair" também avisa do que ainda estava esperando:** o pedaço do "Marcar todos" que o Waze recusou por sessão e espera a confirmação do acesso; a exclusão, a aprovação e a correção de nome de foto que esperam uma nova tentativa depois de uma falha; e a estrela do "Pular e guardar". Antes, confirmar o "Sair" nessa hora descartava tudo isso sem aviso e nada chegava ao Waze.
- **Os avisos de primeira vez que o acesso renovado devolve só voltam quando o app sabe de quem é o novo acesso.** Antes, se outra conta entrava e o perfil dela demorava mais de 4 segundos, a "Rejeição enviada ao Waze em seu nome…" da conta anterior aparecia por alguns segundos para a conta nova.
- **O "Sair", a recusa do acesso e a troca de conta também limpam a lista de categorias do filtro.** Antes elas ficavam na tela, escondidas, até você abrir os Filtros de novo (e iam no relatório do modo dev).
- **Se algum filtro salvo no aparelho foi alterado à mão (estado, área gerenciada ou categorias fora do formato), o app volta ao padrão** em vez de mostrar "Falha ao carregar" a cada abertura.

**As telas e o teclado**
- **O "Como funciona" que abre sozinho na primeira vez agora começa pelo título no celular deitado.** Antes ele abria rolado até o botão "Entendi", com o título e os primeiros passos fora da tela.
- **O aviso dourado "Toque pra assumir o volante" agora leva até a chave do Desfazer.** Antes, no celular deitado e no SE com o modo dev ligado, ele abria a aba certa mas a chave ficava fora da tela, e o destaque piscava onde ninguém via.
- **Quem digita com teclado de entrada em japonês, chinês ou coreano não salva mais o nome do local pela metade.** O Enter que confirma o que você está compondo (e o Esc que o cancela) agora é do teclado, não do app; antes o Enter salvava o nome incompleto e o Esc descartava o que você tinha digitado. Vale também para o código de pareamento e para fechar diálogos.

**A conversa**
- **Se a conversa demora a carregar e você fecha e abre de novo, o app não marca mais como lida uma mensagem que você ainda não viu.** Isso também vale quando o app estava renovando a sessão na hora de fechar a conversa.

**Disponível offline**
- **Se o servidor do mapa pede calma (erro 408, 425 ou 429), o app agora para e espera um pouco, em vez de dizer "Pronto" com o mapa vazio.** Antes, a preparação insistia três vezes em cada pedaço do mapa, dava tudo como "pronto" e, sem sinal, os mapas dos pedidos abriam vazios (e gastava o triplo de pedidos ao servidor). Agora a linha das Preferências diz "Faltou parte", o app espera cerca de um minuto (ou o que o servidor pedir) e continua sozinho no próximo uso.
- **Se o celular está sem espaço para guardar o mapa, a linha das Preferências diz isso:** "Faltou espaço. Libere espaço no aparelho; o app tenta de novo mais tarde." Antes ela dizia "Pronto" mesmo sem nenhum mapa guardado. (Nos quatro idiomas.)
- **O último pedaço da preparação que falhava junto com os outros não some mais.** Antes, em casos raros de muitas falhas seguidas, a preparação terminava "Pronto" sem esse pedaço.
- **Dar "Sair" noutra aba enquanto uma preparação termina não deixa mais uma base vazia do "Disponível offline" para trás** (só o nome da base ficava no aparelho; não havia dado de ninguém).
- **Em navegadores sem aviso entre abas (iPhone antigo, iOS anterior ao 15.4), a aba que termina de preparar depois de outra aba ter guardado uma fila diferente deixa de dizer "Pronto" por engano** e passa a dizer "Ainda não preparado", preparando a própria fila no próximo uso.

**O relatório do modo dev**
- **O relatório sai mesmo se o navegador não responde a uma leitura local** (serviços do app, armazenamento, bases ou caches). Antes, nesse caso o botão ficava em "Juntando tudo…" sem fim e sem aviso. Agora o arquivo sai em até uns 12 segundos e diz quais leituras não chegaram.
- **A leitura do relatório sobre o "Disponível offline" aponta a causa certa** quando a preparação terminou sem cobrir a fila desta aba (a frase falava de "outra fila" mesmo quando era a fila desta aba).

**Bastidores**
- Uma resposta do Waze com a forma quebrada por dentro de um local (um pedido vazio no meio da lista, as fotos, as marcas da categoria ou os pontos de entrada em formato errado) agora aparece como "resposta inesperada do Waze", em vez do "Erro interno" genérico. Vale também para a lixeira de fotos.
- A busca agora recusa, com "Pedido inválido", um estado, uma área gerenciada, uma página, uma caixa de mapa ou uma região que não façam sentido, em vez de buscar a fila do país inteiro (ou de mandar a decisão para o servidor errado do Waze) sem avisar.
- Um local cujo campo de permissão vem vazio no Waze agora entra na fila, como quando o campo não vem.
- O link "Dúvida sobre edição no Waze" do formulário de issues do GitHub abre o WME sem idioma, como o resto do app.

---

## v2026.10.13-02

Décima nona rodada da auditoria. Depois da v2026.10.13-01, conferida em produção com duas contas (155 verificações, nenhuma falha do app), oito auditores revisaram o app de novo, cada um numa área; um deles usou o app de ponta a ponta, nos dois motores e em três tamanhos de tela. A maior parte dos achados foi de consertos da rodada anterior que ficaram incompletos. Nenhum era grave.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**A conversa**
- **Se a conversa não carrega, o app não marca como lida uma mensagem que você nunca viu.** Antes, se a conversa abria com erro ("Não deu pra carregar") e uma mensagem nova chegava com ela na tela, ao fechar o app marcava a conversa inteira como lida no Waze: a mensagem que ficou fora da tela passava a aparecer como "Lida" para quem a mandou e saía do aviso da lista. Agora ela continua não lida, e a lista seguinte volta a avisar.
- **Abrir uma conversa que não carregou não manda mais o pedido de "lida" ao Waze.** Antes, o pedido de "lida" saía junto com o do histórico; se só o histórico falhava, a conversa podia ficar marcada mesmo com a tela dizendo que não carregou. Agora o "lida" só sai depois de o histórico chegar (a abertura pode levar uma fração de segundo a mais, sem pedido novo ao nosso servidor).
- **Reabrir e fechar uma conversa que não carregou não manda um segundo "lida" à toa** quando a mensagem já tinha sido marcada.
- **Se o teclado do celular sobe sobre a conversa, a última mensagem continua à vista.** Antes, a lista encolhia e a última mensagem ficava escondida até você rolar. (Medido no computador, com a tela encolhida; o teclado de verdade e o iPhone não foram testados.)

**A fila, o "Sair" e os avisos**
- **Se você troca de app e volta com o diálogo do "Sair" ainda aberto, a fila não é mais atualizada à toa.** Antes, a busca saía na volta, antes de você decidir se saía; se você confirmava o "Sair", ela era jogada fora. Agora ela espera: se você cancela o diálogo, a fila é atualizada; se confirma, não.
- **O diálogo do "Sair" conta o que ainda falta mandar do "Marcar todos"** quando o Waze para num pedido já tratado por outro editor e o app passa a mandar um por um. Antes o diálogo não dizia nada e o que faltava sumia sem aviso.
- **O diálogo do "Sair" também avisa das decisões que estão esperando a segunda tentativa.** Antes, se o Waze falhava na primeira vez e o app esperava alguns segundos para tentar de novo, o "Sair" nessa hora descartava a decisão sem avisar. Vale para o ✕, o ✓, o "Rejeitar os N" e o "Marcar todos"; a decisão que já está a caminho do Waze continua fora da conta, porque ela chega.
- **Depois que o seu acesso é renovado, o "Rejeitar os N" que ficou da sessão anterior não aparece mais como "Enviando 2…" nem no aviso do "Sair".** Antes, até a resposta do Waze chegar (às vezes quase um minuto), o canto da tela e o diálogo diziam que havia pedidos a descartar, quando eles já tinham voltado para a fila.
- **Se o seu acesso cai e é renovado enquanto um aviso de primeira vez está na tela, o aviso volta.** Antes ("Rejeição enviada ao Waze em seu nome…", o aviso dourado do Desfazer opcional e a dica) saía da tela com o acesso e nunca mais aparecia, sem você ter tido tempo de ler. Agora volta na próxima tela livre. Com outra conta, ao sair do app ou quando o acesso não é renovado, continua como antes.
- **O "Sair" também esquece as categorias que a sua fila mostrava:** quem entra em seguida, no mesmo aparelho, vê no filtro de categoria só as categorias da própria fila (o mesmo vale quando outra conta assume o aparelho).

**O app aberto em duas abas e a conta**
- **Se uma aba perde o acesso antes de carregar o seu perfil e o WME entra de novo com a mesma conta em outra aba, ela ainda lembra de quem era.** Antes, quando uma conta diferente entrava depois, essa aba ficava com a fila, o pedido na tela e o registro de chamadas da conta anterior, e eles iam no relatório de quem entrava.

**Disponível offline**
- **Se você usa o app em duas abas e uma delas pula um pedido (↑) enquanto a outra ainda está preparando o "Disponível offline", a linha das Preferências não diz mais "Pronto" por engano.** Antes, a aba que terminava depois dizia "Pronto — 6 pedidos no aparelho" com o mapa de um deles já apagado do aparelho pela outra aba, e só dava pra notar sem sinal. Agora ela diz "Ainda não preparado" e, no próximo gatilho, baixa só o que falta. Vale também em navegadores sem aviso entre abas (iPhone antigo).
- **Um mapa que o servidor recusa por pressa ou demora (408, 425, 429) agora é tentado de novo**, em vez de ficar de fora da preparação com a linha em "Pronto". Só o mapa que realmente não existe (404 e parecidos) é dado como perdido.
- **O pedido que espera a confirmação da conta, ou que acabou de ser decidido com a foto ainda aberta, não faz mais a aba perder o "Pronto" à toa** quando a outra aba grava a fila.
- **Dar "Sair" noutra aba com um mapa ainda sendo baixado aqui não deixa mais, nem por um instante, o mapa de um pedido de terceiro guardado no aparelho** (e se a outra aba já está preparando o mesmo mapa, o que ela guardou não é apagado por engano).

**Foto e mapa ampliados**
- **Quando o celular interrompe o seu dedo no meio do arraste sobre a foto ampliada (a palma da mão, uma ligação), a foto não troca nem fecha mais.** Antes o cancelamento era tratado como se você tivesse soltado o dedo.
- **Ao arrastar o mapa ampliado por cima da linha de data (Fiji, Chukotka, Aleutas), o botão do Street View abre o lugar certo.** Antes o link saía com uma longitude além de 180°.

**O treino, as Preferências e a Ajuda**
- **O "Treino concluído" volta a aparecer inteiro no celular quando o último exemplo é lido com o ✓.** Antes, nesse caso o card do último exemplo ficava escondido fora da tela, à direita, e alargava a página: o aviso final e o botão "Ir para a fila" saíam da área que você vê e só sobrava a tela escurecida (no iPhone, a página ganhava rolagem para o lado atrás do aviso). Com o ✕ ou o ↑ no último exemplo isso não acontecia.
- **Se você desliga o modo desenvolvedor em outra aba, a chave "Permitir desfazer ações" daqui trava na hora, com a frase de quanto falta.** Antes ela continuava livre, sem explicação, com as Preferências abertas.
- **A Ajuda diz a verdade sobre o que fica no aparelho depois do "Sair".** Antes dizia que ficavam só o idioma e o tema; ficam também as escolhas de fábrica do app (placar zerado, filtros e preferências de fábrica), sem nada seu.
- **Quem usa leitor de tela ouve o motivo quando a chave "Permitir desfazer ações" está travada** ("Disponível depois de tratar N pedidos…"). Antes ouvia só o nome da chave.
- **O aviso "Como funciona" do primeiro acesso agora começa com o foco no "Entendi".** Antes o foco ficava em "Quero treinar antes", e quem apertava Enter para dispensar o aviso começava o treino sem querer. Aberto pela Ajuda ("Ver de novo") continua como era.

**Telas**
- **"Conectar outro aparelho" abre no topo também com o celular deitado.** Antes, no iPhone SE deitado, ele abria rolado até o "Fechar", com o título e a parte de cima do QR escondidos. O mesmo vale para todos os diálogos: abrem sempre no topo, e não onde você os deixou (a Ajuda, depois de tocar na versão no fim dela, reabria no fim).

**Bastidores**
- Uma resposta do Waze com a forma quebrada por dentro (uma lista que vem como número, ou um item vazio no meio dela) agora é tratada como "resposta inesperada do Waze", e não como erro interno nosso. Na tela é a mesma de antes ("Falha ao carregar").
- Os formulários de bug e de sugestão no GitHub apontam a versão para o fim da Ajuda (ⓘ) e citam as três exceções de aprovação (foto nova, excluir foto e corrigir o nome); o README manda o Node da instalação com Apache escutar só no 127.0.0.1.

---

## v2026.10.13-01

Décima oitava rodada da auditoria. Depois da v2026.10.08-01, conferida em produção com duas contas (150 verificações, nenhuma falha), oito auditores revisaram o app de novo, cada um numa área. Os consertos abaixo são os achados que sobreviveram à conferência; nenhum deles era grave.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**A fila e o acesso renovado**
- **Se o seu acesso cai com uma foto aprovada ainda a caminho do Waze e você entra de novo, e a aprovação não chega ao Waze, o pedido volta pra fila.** Antes ele sumia, e o app dizia "Tudo limpo!" com o pedido ainda pendente no Waze.
- **A parte nova da fila que chega não desenha de novo o card que o "Desfazer" acabou de devolver.** Antes, se você desfazia o último pedido enquanto a próxima parte da fila carregava, o card era refeito quando ela chegava: o foco do teclado saía do ✕, a foto voltava para a primeira e, com o mouse, o card que você estava arrastando se perdia debaixo do dedo.
- **Se você troca de app (ou fecha o app) logo depois de decidir o último pedido da fila, a fila é atualizada quando você volta, e não mais com o app já indo embora.** Antes a busca saía justo nessa hora, sem o limite de tempo de 45 segundos: com o sinal ruim ela podia ficar pendurada e o "Tentar de novo" não fazia nada até recarregar. O mesmo vale para a foto aprovada, excluída ou renomeada ainda no prazo do "Desfazer".
- **O "Rejeitar os N" cancelado porque você trocou de app não deixa mais a fila em "Falha ao carregar".** Antes, se o sinal tinha voltado nesse meio tempo, os pedidos voltavam pra fila mas a busca que ia atualizá-la nunca acontecia.
- **Abrir o "Sair" logo depois de decidir o último pedido não gasta mais uma busca à toa.** A decisão continua saindo na hora em que o diálogo abre; a atualização da fila espera: se você cancela o "Sair", ela acontece; se confirma, não acontece.

**Os avisos e o "Sair"**
- **Os avisos que estavam na tela quando o seu acesso acaba saem com ele.** Antes, o "Marcando N como lidos…", o "Rejeitando N…" da recusa automática, o aviso dourado de que o Desfazer ficou opcional, a dica e o aviso da primeira rejeição ou leitura continuavam por cima da tela de entrada — e tocar neles abria os Filtros sem você estar logado, e o que você mexia ali era gravado. Agora eles saem quando você sai do app, quando o acesso cai e quando outra conta entra (a "Rejeição enviada ao Waze em seu nome" da conta anterior não aparece mais sobre a fila de quem entrou).
- **O "Enviando N…" não fica mais no canto da tela de entrada.** E, no "Rejeitar os N" e na recusa automática, ele passa a contar os pedidos que faltam (5, 4, 3…), em vez de dizer "2" ou "1".
- **O diálogo do "Sair" conta também os pedidos de um "Rejeitar os N" ou de um "Marcar todos" que ainda não foram ao Waze.** Antes, com o lote a caminho, o diálogo não dizia nada e o "Sair" descartava o resto do lote sem avisar. A frase vai baixando conforme os pedidos saem.
- **O diálogo do "Sair" avisa quando uma alteração de foto (excluir ou aprovar) ainda espera a vez de ir ao Waze** (com o Waze lento, logo depois de tocar na lixeira): "1 alteração de foto esperando envio será descartada: ela não chega ao Waze." Antes ela era descartada sem aviso, depois de a tela já ter dito que a foto saiu.
- **Ao abrir as Preferências, a chave "Permitir desfazer ações" já mostra o que falta.** Antes, se o seu total de pedidos tratados caísse da cota, a chave aparecia liberada e ligada até você tocar nela.
- **"Acesso renovado pelo WME — sua fila continua aqui." só aparece se havia fila.** Antes saía também quando você abria o app com o acesso vencido e ainda não havia fila nenhuma.
- **O "Sair" dado em outra aba enquanto esta confere a extensão tira o "Entrando pelo WME…".** Antes ele ficava na tela junto do "Bem-vindo!" até a extensão responder.
- **No iPhone, o convite para instalar reconhece o navegador Yandex e o app do Bing** e manda procurar no menu do navegador, não na barra do Safari.

**O app aberto em duas abas e a conta**
- **Se o seu acesso cai antes de o app carregar o seu perfil e outra conta entra noutra aba, a aba que tinha caído também esquece o que era da conta anterior.** Antes ela ficava na tela de entrada com a fila, o pedido que estava na tela e o registro de chamadas de quem estava, e esse registro ia junto no relatório de quem entrava depois.

**Disponível offline**
- **Com o app aberto em duas abas e a "Disponível offline" ligada, se numa aba você pula um pedido, a linha das Preferências da outra aba deixa de dizer "Pronto" sobre um pedido cujo mapa já saiu do aparelho.** Antes, sem sinal, ela dizia que estava tudo guardado e o mapa desse pedido abria vazio. Agora ela volta a "Ainda não preparado" e, com sinal, baixa só o que falta.
- **Se você dá "Sair" numa aba enquanto a outra ainda está guardando mapa, nada do que a outra baixava volta pro aparelho.** Antes, um pedaço de mapa (com o endereço de um pedido de outra pessoa) e a anotação da última preparação podiam reaparecer depois do "Sair".
- **O relatório do modo dev conta os pedaços de mapa que falharam sem passar do número que o mapa pediu**, e mede a idade da fila guardada pela última gravação (o carimbo da fila vai à parte).

**A conversa**
- **Se o app não conseguia reabrir o histórico de uma conversa (sinal ruim, Waze fora) e você já tinha lido a mensagem nova que chegou, ela continuava aparecendo como "1 mensagem nova" e quem mandou nunca via "Lida".** Agora o app marca como lida ao fechar a conversa. A mesma coisa valia para uma conversa aberta pela primeira vez, quando a resposta chegava ao vivo e o histórico falhava.
- **Ao mandar um pedido aberto, a lista de mensagens que já estava no fim continua no fim**; a última mensagem não fica escondida atrás da prévia do pedido.

**Bastidores**
- A busca de pedidos recusa um país inválido em vez de abrir a fila do Brasil sem avisar.

---

## v2026.10.08-01

Décima sétima rodada da auditoria. Depois da v2026.10.07-05, conferida em produção com duas contas, oito auditores revisaram o app de novo — um deles usando o app de ponta a ponta, como um editor usaria, nos dois motores, em três tamanhos de tela e nos quatro idiomas. O achado mais sério: com o acesso vencido e a extensão logada no WME, o app renovava o acesso mas mostrava "Tudo limpo!" no lugar da fila. Os consertos cobrem a fila e o acesso renovado, o app aberto em duas abas, o "Sair", a foto ampliada, a presença e a conversa, o "Disponível offline", o treino e as Preferências, o convite de instalar no iPhone, as telas estreitas, o teclado e o leitor de tela.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**A fila e o acesso renovado**
- **Se você abre o app com o acesso vencido e a extensão logada no WME, a sua fila chega.** O app renova o acesso sozinho pela extensão, mas a busca que tinha falhado antes da renovação não era feita de novo: a tela dizia "Tudo limpo!" com os pedidos pendentes no Waze. Se a fila tinha mais de uma página, você decidia a primeira e via "Tudo limpo!" (com confete e a conquista "Tudo limpo") sem nunca receber a segunda. Era o caminho mais comum da renovação. Agora, renovado o acesso, a fila é buscada de novo.
- **A fila que estava carregando quando o seu acesso caiu não aparece mais por baixo da tela de entrada.** Antes, os pedidos que chegavam depois da queda entravam na fila mesmo assim, e o leitor de tela anunciava "Novo pedido: …" com você na tela de entrada.
- **Se o seu acesso cai com um ✕, um ✓ ou o "Marcar todos" ainda a caminho do Waze e você entra de novo (pelo arquivo de cookies, pelo código ou pela sessão da outra aba), o que não chegou ao Waze volta pra fila.** Antes ele sumia, e depois do último card o app dizia "Tudo limpo!" com esses pedidos ainda pendentes.
- **Se o sinal volta (ou, com "Minha área", o seu perfil chega) logo depois de você decidir o último pedido da fila, a decisão não vai mais pro Waze antes da hora.** Antes o "Desfazer" sumia no meio dos 3 segundos e o ✕ saía na hora. Agora a decisão espera o fim do "Desfazer", e só então a fila é atualizada. O "Tentar de novo" continua mandando na hora, como o ↻.
- **Com a recusa automática ligada, se o seu acesso cai e é renovado com um pedido dela ainda a caminho do Waze, o "Restam" desce quando ele chega lá.** Antes ele ficava um acima por pedido, e a fila terminava em "Tudo limpo!" com "Restam 1".
- **"Falha ao carregar" mostra "Restam —", não mais "Restam …".** Tocando ↻ (ou aplicando um filtro) enquanto a abertura ainda esperava o seu perfil, a busca nova que falhava deixava o contador dizendo que ainda carregava.
- **O lugar que você escolhe nos Filtros carrega na hora, mesmo enquanto o app ainda confere onde você edita.** Antes, com a fila vazia no lugar escolhido, a tela ficava carregando até o app terminar de conferir o lugar antigo — com a América do Norte lenta, 14 segundos — e a conferência ainda era jogada fora.
- **Com "Primeiro os de…" ligado, a barra sai da tela enquanto a próxima parte da fila carrega** (e no ↻). Antes ela ficava por cima da tela de carregamento contando pedidos que já não estavam lá ("1 de 1"). Ela volta se a próxima parte trouxer pedidos da mesma pessoa. E desfazer o último pedido dessa pessoa traz a barra de volta também quando o pedido seguinte é de outra pessoa, como já trazia no fim da fila.

**O app aberto em duas abas e a conta**
- **Com o app aberto em duas abas da mesma conta, quando o acesso de uma cai, a outra continua guardada no aparelho.** Antes, se cada aba tinha entrado por conta própria, a queda numa delas deixava o aparelho sem acesso nenhum: a outra seguia funcionando, mas recarregá-la (ou fechar e abrir o app de novo) levava à tela de entrada. O "Sair" continua saindo das duas.
- **Com o app aberto em duas abas da mesma conta, o que uma aba decide antes de terminar de carregar o seu perfil também sai da fila da outra, assim que o perfil chega.** Antes, logo depois de entrar pela extensão (ou com a internet falhando ao carregar o perfil), a outra aba seguia com esses pedidos como card, e o ✕ de lá mandava uma segunda decisão ao Waze: lido e rejeitado.
- **O "Sair" vale também pra outra aba que tinha caído na tela de entrada logo ao abrir o app.** Antes, o "Sair" dado noutra aba não chegava a ela, e ao voltar pra ela o app entrava de novo sozinho pela extensão do WME — depois de você ter pedido pra sair.
- **O "Sair" de outra aba não fecha mais o "Colar cookies" de uma aba que está na tela de entrada conferindo a extensão.** Antes, o que você estava colando sumia, e a aba (que nem estava logada) dizia "Você saiu em outra aba do navegador".
- **Se outra conta entra no app noutra aba enquanto esta confere o seu acesso pela extensão, a aba que tinha caído na tela de entrada também esquece o que era da conta anterior** (a fila, o pedido que estava na tela e o registro de chamadas). O que você estiver colando no "Colar cookies" continua no lugar.
- **Com o app aberto em duas abas na tela de entrada, colar os seus cookies numa delas enquanto a extensão do WME entra pela outra não derruba mais o acesso que a extensão acabou de dar.** Antes, a aba dos cookies apagava esse acesso no servidor: a outra mostrava "Falha ao carregar", caía e entrava de novo no Waze no seu nome.

**O "Sair", o "Marcar todos" e a fila de envio**
- **Tocar em "Sair" logo depois de decidir um pedido manda a decisão ao Waze.** Antes, com o "Desfazer" ainda na tela, o "Sair" descartava a decisão sem avisar, e o "Desfazer" ficava por cima do diálogo. Agora ela sai quando o diálogo abre — como já saía ao abrir a conversa ou o "Marcar todos" —, e o mesmo vale pra uma foto aprovada, excluída ou renomeada ainda no prazo do "Desfazer".
- **Quando o seu acesso cai, o "⏰ esperando envio" não fica mais na tela de entrada.** Antes ele aparecia no canto do "Bem-vindo!", com o relógio de "sem sinal" mesmo com a internet funcionando. A decisão continua guardada e sai quando você entra de novo — o número volta junto.
- **O "Marcando N como lidos…" fica na tela até o lote terminar, e sai quando aparece o "N pedidos marcados como lidos 👍".** Antes ele sumia depois de 4 segundos com o lote ainda a caminho (e o canto da tela dizia "Enviando 1…" com 5 pedidos saindo), ou ficava na tela junto do "N marcados". O canto agora conta os pedidos do lote. No Galaxy Fold, onde o aviso cobre os botões do card, tocar nele o fecha.

**Foto ampliada**
- **Com o último pedido da fila, a foto que você tira (ou o nome que você corrige) pela foto ampliada não vai mais pro Waze antes da hora quando o sinal volta.** Aprovando a foto nova do último pedido e tirando a foto velha (ou corrigindo o nome) logo antes de fechar a foto, a volta do sinal cortava os 3 segundos do "Desfazer" e a mudança saía na hora. Agora ela espera o "Desfazer" terminar, e só então a fila é atualizada.
- **Tocar na lixeira, desfazer e aprovar outra foto do mesmo local não deixa mais a aprovação esperando.** Com o Waze lento, a aprovação feita depois do Desfazer esperava uma conferência da lixeira que não servia mais pra nada, por até 10 segundos, com o pedido travado em "Espere a aprovação…". Agora ela sai no fim dos 3 segundos do Desfazer, como sem a lixeira.
- **Com leitor de tela, desfazer a exclusão de uma foto volta a dizer qual foto voltou, também quando você tinha navegado até ela.** Com o mesmo texto ("Foto 1 de 3" de novo), alguns leitores de tela não repetem a frase; sem o Desfazer, a segunda exclusão seguida ("Foto excluída" duas vezes) também passava calada. Agora o app limpa a frase e a diz de novo um instante depois.

**Presença e conversa**
- **Fechar uma conversa reaberta antes de ela terminar de carregar não a deixa mais como não lida.** Quando a conversa ainda esperava as mensagens anteriores, o seu acesso ser renovado sozinho ou o carregamento da abertura anterior, a mensagem que tinha chegado com ela fechada — e que você viu ao reabrir — continuava não lida no Waze se você fechasse logo: quem mandou não via "Lida", e ela voltava na pílula 👥 como "1 mensagem nova". Agora o app avisa o Waze de que você leu, ao fechar ou assim que der. Vale também se você troca de app em vez de fechar.
- **Logo depois de o seu acesso ser renovado pelo WME, o app não mostra mais "Conexão instável — sua sessão continua válida." por causa de algo da conversa que tinha saído antes.**
- **A resposta que chega logo depois de o app abrir não aparece mais como "2 mensagens novas" numa conversa que você ainda não abriu.**
- **No celular, abrir uma conversa não abre mais o teclado por cima dela.** O teclado subia na hora, cobrindo metade das mensagens justo quando você abria a conversa pra ler. Agora ele só sobe quando você toca no campo. No computador, o cursor continua indo direto pro campo.

**Disponível offline**
- **Com o app aberto em duas abas com os mesmos pedidos, a linha do "Disponível offline" não diz mais "Ainda não preparado" (nem, sem sinal, "O mapa e as fotos chegam quando houver sinal") com tudo já no aparelho.** Antes, cada aba guardava a mesma fila como se fosse outra: a primeira passava a negar o que tinha preparado, e as duas preparavam a fila inteira de novo a cada uso, sem parar. Agora a preparação de uma vale pra outra.
- **O pedido que você decidiu em outra aba não volta mais como card quando o app reabre sem sinal, se esta aba ainda estava conferindo de quem é a conta.** Antes, ele podia ficar guardado no aparelho como pendente, e decidi-lo de novo mandava uma segunda decisão ao Waze.
- **Dar "Sair" numa aba não deixa mais a fila de pedidos guardada no aparelho por causa da outra aba**, que regravava os pedidos que o "Sair" tinha acabado de apagar.

**Treino, avisos e Preferências**
- **O aviso de primeira vez que ficou esperando enquanto você treinava aparece quando o treino acaba, por qualquer caminho.** Antes, saindo pelo "Sair" da faixa ou pelo ↻, ele só aparecia na próxima vez que você abria e fechava os Filtros, fora de hora.
- **Um aviso de primeira vez que estava na tela quando você abriu o treino não fica mais por cima dos exemplos.** O aviso do seu primeiro ✕ e o "Mandou bem, wazer!" ficavam sobre o card de treino e a faixa "nada é enviado ao Waze", e pareciam falar do treino. Agora eles saem quando o treino abre e voltam, inteiros, quando ele acaba.
- **Com as Preferências abertas, o "Permitir desfazer ações" acompanha o seu placar.** Se a decisão que completava os pedidos necessários voltava (pelo "Desfazer" ou porque o Waze a recusou), o interruptor continuava liberado, e desligá-lo não desligava nada. Agora ele trava na hora e diz quantos pedidos faltam.
- **A descrição do "Permitir desfazer ações" diz que ele vale pra cada ação** ("…pra você desfazer cada ação antes do envio"), e não só pro "Lido" e o "Rejeitar".

**Instalar no iPhone**
- **No Opera, no DuckDuckGo e no app do Google do iPhone, o convite pra pôr o Waze Places na Tela de Início manda tocar em Compartilhar "no menu do navegador"**, e não mais na barra do Safari. Como nos outros navegadores, ele não aparece num iPhone com iOS anterior ao 16.4.
- **Dentro do Facebook, do Instagram e de outros apps que abrem links por dentro, o convite não aparece mais**: ali não dá pra pôr apps na Tela de Início. No Safari ele segue como sempre.

**A tela em celulares estreitos**
- **No Galaxy Fold e no iPhone SE de 2016, o card não dá mais um pulinho a cada decisão.** O número do placar que muda pula, e esse pulo crescia o placar 2 pixels e empurrava o card pra baixo e de volta, a cada ✕, ✓ ou ↑.
- **No Galaxy Fold, os dois botões dos diálogos cabem no diálogo.** Em francês, o "Se déconnecter" do "Sair" saía pela borda, cortado, e o diálogo rolava de lado; em outros diálogos e idiomas os botões encostavam na borda. Agora o texto que não cabe quebra dentro do botão. Em telas a partir de 320 de largura, nada muda.
- **Os ícones ao lado do texto dos botões não ficam mais espremidos quando o texto quebra em duas linhas**: na tela de entrada, no "Conectar outro aparelho" (o "Copiar link" e o "Sem câmera?" ficavam finos em todo celular), no "Marcar todos" e na Ajuda.
- **O "Sair" da faixa do modo treino tem a área de toque inteira** no Galaxy Fold, no iPhone SE e com o celular deitado.

**Teclado e leitor de tela**
- **Pelo teclado, decidir com as setas com o foco num botão do pedido leva o foco ao mesmo botão do pedido seguinte**, como já acontecia com o Enter. Antes o foco se perdia, e quem usa teclado ou leitor de tela voltava pro topo da página.
- **Trocar o idioma com um pedido na tela não deixa mais o leitor de tela com o anúncio do pedido no idioma de antes.**

**Textos e ícones**
- **Em francês, a idade de um pedido de meses diz "il y a 2 mois", e não mais "il y a 2 m."** Em francês "m" se lê metro (minuto é "min"): o mesmo engano do "há 9m" que já tinha acontecido em português. Em espanhol, pelo mesmo motivo, só os meses ficam por extenso, e horas, minutos e dias passam a sair abreviados ("hace 5 h").
- **Os avisos da primeira rejeição e da primeira marcação como lido saem com o ícone de informação.** Antes saíam com o relógio, que no app quer dizer "esperando envio" — sobre uma decisão que já tinha saído.
- **A Privacidade, na Ajuda, conta tudo o que a conversa guarda no aparelho:** além de quais conversas são do app e até onde cada pessoa leu, até onde você leu o que o Waze ainda não marcou como lido, e a identificação deste aparelho no chat do Waze e das mensagens que ele ainda vai confirmar. Nada disso é texto de mensagem, e tudo sai no "Sair".

**Modo Desenvolvedor**
- **O relatório não acusa mais "navegação privada, cookies bloqueados ou armazenamento cheio" quando quem tirou o acesso do aparelho foi a queda da sessão em OUTRA aba.** Agora ele só acusa quando o navegador de fato não consegue guardar nada, e diz o erro.
- **O relatório explica a linha do "Disponível offline"**: diz se a última preparação cobre a fila guardada no aparelho e, quando não cobre, por quê.

**Manuais**
- **README (free tier do Cloudflare):** a conta das escritas da lixeira de foto no KV vale também com o Desfazer desligado e na exclusão que espera outra escrita de foto do mesmo local: 2 por exclusão, ou 1 com a lista relida por outra exclusão ainda valendo.
- **CHANGELOG da v2026.10.07-05:** o teto de 4 segundos do "Tudo limpo!" com o perfil demorando vale **sem "Minha área"**; com ela, a espera é a da decisão do lugar.

### Notas
- Os testes automáticos do **"Disponível offline"** passaram a rodar também no **motor do Safari** (o WebKit, o de todo navegador do iPhone). Cobrem a foto guardada no aparelho, o diagnóstico que sobrevive a fechar o app, o app aberto em duas abas e o botão do modo dev. As partes que dependem do modo offline com o app instalado (o mapa e as fotos sem sinal, a fila guardada) seguem testadas só no motor do Chrome, por um limite da ferramenta de teste no motor do Safari.
- Três testes que às vezes reprovavam sem defeito no app passaram a esperar o fim do que medem: uma decisão conferida 20 ms depois da resposta, a medida do convite de instalar no meio do pulo do placar, e a preparação do "Disponível offline" dada por pronta pelo resultado de uma preparação anterior.

### Ficou pra decisão
- **Num iPhone com iOS anterior ao 15.4, com o app aberto em duas abas, uma decisão que esperava sinal pode ir ao Waze duas vezes quando a rede volta.** O Waze responde "já tratado" à segunda, e o placar e o Histórico contam uma vez só. Nos navegadores de hoje isso não acontece.
- **Em francês, no Galaxy Fold, o "Se déconnecter" do "Sair" quebra no meio da palavra** ("Se décon-necter"). Pôr os dois botões um embaixo do outro nas telas muito estreitas resolveria, mas é layout novo e pede mockup.
- **Em francês, num pedido de meses no Galaxy Fold, o tipo do pedido pode sair cortado** ("Nouvelle ph…"), porque "il y a 2 mois" é mais largo. No iPhone SE e no Pixel, nada é cortado.
- **Com o app aberto em duas abas com filas DIFERENTES e o "Disponível offline" ligado, trocar de aba baixa de novo o mapa dos pedidos que só a aba em uso tem** (o aparelho guarda uma fila só). Limitar isso a uma vez a cada 20 minutos é uma opção.

## v2026.10.07-05

Décima sexta rodada da auditoria. Depois da v2026.10.07-04, conferida em produção com duas contas, sete auditores revisaram o app de novo. Não houve achado grave. Os consertos cobrem o app aberto em duas abas e o acesso renovado, a foto ampliada, a presença e a conversa, "Minha área" e os Filtros, a entrada e a conta, o "Disponível offline", a fila e o teclado, o Histórico e o convite de instalar no iPhone.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**O app aberto em duas abas e o acesso renovado**
- **Se o seu acesso cai e é renovado com um ✕ ou ✓ ainda a caminho do Waze, e a decisão chega lá, o pedido não volta mais como card quando o app reabre sem sinal.** Antes, com "Disponível offline" ligado, ele voltava na fila guardada no aparelho: decidi-lo de novo mandava uma segunda decisão ao Waze, o app dizia "Já tratado por outro editor 👍" sobre a sua própria decisão e o placar contava duas vezes (com ✓ e depois ✕, as duas valiam no Waze). Vale também pro "Rejeitar os N" e pra recusa automática.
- **O que a recusa automática rejeita numa aba enquanto o acesso dela está sendo renovado também sai da fila da outra aba.** Antes a outra aba não ficava sabendo, e o pedido seguia lá como card.
- **Se o seu acesso cai no meio do "Marcar todos" (ou de uma foto aprovada) e você entra de novo com a mesma conta, o que já tinha sido marcado também sai da fila da outra aba.** Antes ela seguia com esses pedidos como card, e o ✕ ali mandava uma segunda decisão ao Waze: lido e rejeitado.
- **A aba cujo acesso está sendo renovado também fica sabendo do que você decide na outra.** Antes, o que o "Marcar todos", a recusa automática ou uma foto aprovada decidiam na outra aba nesse meio continuava como card nela depois da renovação, e o ✕ mandava uma segunda decisão ao Waze (Lidos 5 + Rejeitados 1 pra 5 pedidos). Agora o pedido na tela diz que já foi decidido em outra aba, e os outros saem da fila.
- **Quando uma aba confere de quem é a sessão (depois de você entrar de novo em outra aba) e vê que é a mesma conta, os botões ✕ ↑ ✓ voltam a funcionar na hora.** Antes, pra quem edita em outra região do Waze, eles ficavam apagados alguns segundos a mais e não respondiam ao toque, enquanto as setas do teclado já decidiam.

**Foto ampliada**
- **Se você fecha o app (ou troca de app) logo depois de excluir uma foto com o Waze lento, a exclusão sai mesmo assim.** Ao tocar na lixeira, o app confere a lista de fotos do local; quando isso passava dos 3 segundos do Desfazer, a exclusão ficava esperando, e fechar o app nesse meio a perdia: a foto continuava no mapa, sem aviso. O mesmo valia pra aprovar uma foto logo depois de tocar na lixeira. Agora ela sai na hora em que o app fecha, como já saía quando o "Desfazer" ainda estava na tela.
- **Trocar de app logo depois de tocar na lixeira não desfaz mais, no Waze, a aprovação de outra foto do mesmo local, nem devolve a foto que você excluiu.** Com o Waze lento, a conferência da lixeira podia chegar depois da sua aprovação (ou da exclusão) e deixar guardada a lista de antes; a exclusão seguinte nesse local, nos 15 segundos, mandava de volta a foto excluída e a recém-aprovada como pendente, com a tela mostrando o contrário. Agora a conferência de cada toque na lixeira serve só à exclusão daquele toque.

**Presença e conversa**
- **A resposta que chega logo depois de você ler uma conversa não aparece mais como "2 mensagens novas" quando o Waze confirma a sua leitura antes de ela chegar.** Ao fechar a conversa, o app avisa o Waze de que você leu; a atualização da lista que saía nesse meio contava junto a mensagem que você já tinha lido, e a pílula 👥 ficava em "2" até a atualização seguinte. A versão anterior tinha consertado só o caso em que a resposta chegava antes dessa confirmação; este é o mais comum.
- **Com leitor de tela, o "Tentar de novo" de uma conversa que não carregou, tocado enquanto o seu acesso é renovado sozinho, não deixa mais o leitor dizendo "Não deu pra carregar a conversa."** A tela já mostrava "Carregando a conversa…", mas quem percorria a conversa continuava ouvindo a falha até o seu perfil chegar. Vale também pra "Não deu pra carregar as mensagens anteriores.".
- **Reabrir uma conversa enquanto o seu acesso é renovado sozinho não traz mais de volta "Não deu pra carregar as mensagens anteriores." de uma tentativa antiga.** A conversa reabre como quando o acesso já está pronto, com o "Ver mensagens anteriores".
- **Tocar em "Ver mensagens anteriores" enquanto o seu acesso é renovado sozinho não deixa mais a conversa reaberta como não lida.** Antes, o app trocava o carregamento da conversa pelo das mensagens anteriores: a mensagem que tinha chegado com a conversa fechada, e que você viu ao reabrir, continuava não lida no Waze e voltava na pílula 👥 como "1 mensagem nova". Agora a conversa carrega primeiro, como quando o acesso já está pronto, e as anteriores vêm no toque seguinte.
- **Reabrir uma conversa enquanto as mensagens anteriores dela ainda estão carregando também não a deixa mais como não lida.** Antes, o app esperava as anteriores e não carregava a conversa de novo: a mensagem que você viu ao reabrir continuava não lida no Waze e voltava na pílula 👥 como "1 mensagem nova". Agora a conversa é carregada assim que as anteriores chegam.
- **Se você troca de conversa enquanto a anterior ainda está carregando, a conversa nova não pula mais sozinha pro fim** quando a anterior termina de carregar.

**"Minha área" e Filtros**
- **Quando o servidor de outra região recusa a pergunta sobre onde você edita, o app não fica mais perguntando sem parar.** Antes, com essa recusa, o aviso "Conexão instável — sua sessão continua válida." voltava a cada segundo, o "Tudo limpo!" era anunciado de novo e a tela piscava, sem fim. Agora o app avisa uma vez e pergunta de novo quando você toca em "Verificar novamente", "Tentar de novo" ou ↻.
- **O lugar que você escolhe nos Filtros vale.** Quando o app não tinha conseguido descobrir, ao abrir, onde você edita, voltar à mão ao Brasil fazia ele perguntar de novo e levar você de volta à América do Norte, logo depois de você trocar em Filtros. Depois de um aviso de conexão instável, ele abria uma fila que não existe, com "Tudo limpo!".
- **Com a fila vazia, o "Restam" mostra 0 ao lado do "Tudo limpo!"**, e não mais "…", como se ainda estivesse carregando.
- **Sem "Minha área", se o seu perfil demora a chegar, a fila vazia mostra o "Tudo limpo!" em até 4 segundos.** Antes, com a internet lenta, a tela de carregamento podia ficar até 45 segundos, também pra quem edita no país da fila e ia ver "Tudo limpo!" de qualquer jeito. (Com "Minha área", a fila espera o app descobrir onde você edita. Esta linha dizia "em até 4 segundos" sem a ressalva, corrigida na v2026.10.08-01.)

**Entrada e conta**
- **Se você abre um link de pareamento que não vale mais e, enquanto o app confere o código, cola e confirma os seus cookies, o app entra só com os cookies.** Antes, com a extensão instalada, o app também pedia pra extensão entrar: a conta do WME trocava a que você tinha colado (ou o contrário, com o aviso "Outra conta entrou neste aparelho" sobre a sua entrada), e uma das duas entradas continuava valendo no servidor depois do "Sair". Se você colou e ainda não confirmou, o que está colado fica no "Colar cookies".
- **Ao voltar a uma aba que está na tela de entrada, o que você cola no "Colar cookies" (ou digita no "Entrar com um código") enquanto o app ainda confere a extensão não some mais.** Antes, quando a extensão respondia, ela entrava com a conta do WME e apagava o que você estava colando — ou abria o "Acesso restrito" por cima. Agora o que você colou fica, e quem decide é você.
- **Com o app em duas abas, abrir os Filtros enquanto o seu acesso é renovado não faz mais a aba usar, escondido, o acesso da outra.** Antes, se a renovação não desse certo, a aba ficava na tela de entrada com o acesso da outra: voltar a ela não abria o app, e o "Sair" dado na outra fechava o "Colar cookies" desta, apagando o que estava sendo colado.
- **Quando outra conta entra no app noutra aba, a aba que tinha caído na tela de entrada também esquece o que era da conta anterior** (a fila, o pedido que estava na tela e o registro de chamadas), como já esquecia com o "Sair". O "Colar cookies" que você estiver preenchendo lá continua como está.

**Disponível offline**
- **Com "Minha área" ligada, a fila guardada aberta sem sinal não é mais trocada quando o sinal volta.** Antes, quando o app conseguia carregar o seu perfil de novo, ele refazia a fila: o pedido da tela trocava, os que você tinha pulado voltavam como o próximo card, e a decisão que você tinha acabado de tomar ia pro Waze na hora, sem os 3 segundos do Desfazer. Agora a fila continua de onde você parou, como já acontecia sem "Minha área". Vale também se o sinal volta com o treino aberto: ao sair do treino, você encontra a sua fila como deixou, sem os pulados de volta.
- **O que o "Marcar todos" já marcou não volta mais como card quando o app reabre sem sinal.** Se o "Disponível offline" se preparava no meio do lote (por exemplo, quando o sinal voltava), ele guardava no aparelho os pedidos do lote como se ainda estivessem pendentes: reaberto sem sinal, 25 dos 30 pedidos marcados voltavam, e o ✕ num deles ia pro Waze. O mesmo valia pro pedido de foto que você acabou de aprovar com a foto ainda aberta.
- **Com o app aberto em duas abas com filas diferentes, a linha do "Disponível offline" não diz mais "Pronto" na aba cuja fila não é a que está guardada no aparelho.** Ela diz "Ainda não preparado", e a preparação dessa aba roda sozinha no próximo uso, baixando de novo o mapa que a outra aba tinha tirado do aparelho. Antes a linha dizia "Pronto — 12 pedidos no aparelho" com 6 deles sem mapa.
- **Quando a sua sessão cai numa aba enquanto a fila carrega, essa aba não usa mais, escondido, o acesso da outra aba aberta.** Com o "Disponível offline" ligado, a fila que chegava depois da queda fazia a aba (já na tela de entrada) pegar o acesso da outra, e, se a carga falhava, a fila guardada abria por baixo da tela de entrada.

**A fila e o teclado**
- **Com "Primeiro os de…" ligado, a barra sai da tela quando o último pedido dessa pessoa é o último da fila.** Antes ela ficava por cima do "Tudo limpo!" dizendo "1 de 1". Se você desfaz esse último pedido, a barra volta junto com ele.
- **Pelo teclado, com o foco na barra "Primeiro os de…", quando as setas decidem o último pedido dessa pessoa, o foco vai pro pedido seguinte** (pro "Ver +N" dele, ou pro ✕), ou pro "Verificar novamente" quando a fila acaba. Antes ele se perdia, e quem usa teclado ou leitor de tela voltava pro topo da página.

**Histórico, conquistas e Ajuda**
- **Os avisos que aparecem uma vez só não se perdem mais atrás de uma janela aberta.** O aviso do seu primeiro ✕ e do primeiro ✓, o "Mandou bem, wazer!" de quando o Desfazer passa a ser opcional e a dica "Você não desfez nenhum dos últimos 20 pedidos" saíam escondidos atrás dos Filtros, da Ajuda ou da foto ampliada quando a sua decisão chegava ao Waze com eles abertos, e nunca mais apareciam. Agora eles esperam você fechar a janela. Com o app em segundo plano, esperam você voltar.
- **O ponto no botão de Filtros não acende mais por uma conquista que ainda não aparece na tela.** Logo ao abrir o app, antes de o seu perfil carregar, o "Curador" ou o "Corretor" ganho e ainda não visto acendia o ponto, mas a vitrine ainda não mostrava as conquistas de nível 6: o toque levava ao Histórico com "1 de 14", sem nada destacado, e a conquista contava como vista sem você vê-la. Agora o ponto acende quando o perfil chega, e o toque leva até ela.

**Instalar no iPhone**
- **No Chrome, no Firefox e no Edge do iPhone, o convite pra pôr o Waze Places na tela inicial diz onde fica o "Compartilhar" nesses navegadores**: "Toque em Compartilhar, no menu do navegador". Antes ele mandava procurar a barra do Safari, um navegador que você não estava usando. Num iPhone com iOS anterior ao 16.4, em que esses navegadores não põem apps na Tela de Início, o convite não aparece mais; no Safari ele segue como sempre.

### Ficou pra decisão
- **Quem edita só na América do Norte ou em Israel e tem o perfil demorando mais de 4 segundos ao abrir o app pode ver o "Tudo limpo!" por um instante antes de a fila aparecer.** É o preço do teto de 4 segundos, que tirou a espera de até 45 segundos de todo mundo.
- **O convite de instalar no iPhone não cabe sem rolar no iPhone SE de 2016 (em português, espanhol e francês) nem no Galaxy Fold em francês**: o "Agora não" fica abaixo da dobra. Já era assim antes desta versão; consertar muda o layout e pede mockup.
- **O Cloudflare troca dois cabeçalhos de segurança na borda** (o X-Frame-Options e o Referrer-Policy, pela opção "Add security headers"). Não muda nada pra quem usa o app, e o de referência que ele manda é até mais estrito; a escolha é de configuração do painel.

## v2026.10.07-04

Décima quinta rodada da auditoria. Depois da v2026.10.07-03, conferida em produção com duas contas, sete auditores revisaram o app de novo. Não houve achado grave. Os consertos cobrem o app aberto em duas abas, a foto ampliada, a presença e a conversa, "Minha área" e os Filtros, a entrada e a conta, o "Disponível offline", o Histórico e a Ajuda, e o modo dev.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**"Marcar todos" e o app aberto em duas abas**
- **Se o "Marcar todos" para no meio com "Conexão instável — sua sessão continua válida", o pedido que você decidiu em outra aba nesse meio também fica de fora do lote.** Antes o app mandava de novo a parte que tinha parado, e esse pedido ia junto pro Waze como lido e contava duas vezes: "Lidos 30 + Rejeitados 1" pra 30 pedidos, e o aviso dizia "30 pedidos marcados". Agora ele fica de fora, como já ficava sem a interrupção.
- **Com "Primeiro os de…" ligado, quando você decide em outra aba todos os pedidos dessa pessoa, a barra sai da tela**, como já saía quando acabavam os pedidos dela. Antes ela ficava dizendo "0 de 3", e o leitor de tela anunciava "os 0 pedidos". Pelo teclado, o foco que estava na barra vai pro ✕ do pedido na tela.
- **A recusa automática não rejeita mais um pedido que você acabou de decidir em outra aba.** Com a recusa de um autor rodando numa aba, o pedido dele que você marcava como lido na outra ainda era rejeitado aqui segundos depois: o Waze recebia as duas decisões e o placar contava duas vezes. Agora vale a primeira decisão, e o pedido sai da fila desta aba.
- **Os pedidos que estavam chegando quando você decidiu em outra aba não voltam mais como card.** Ao abrir uma segunda aba, tocar em ↻ ou trocar um filtro, a fila que chegava trazia o pedido que você tinha acabado de decidir na outra, e decidi-lo de novo mandava uma segunda decisão ao Waze.
- **O que o "Marcar todos" marca, ou a foto que você aprova, enquanto o seu acesso está sendo renovado também sai da fila da outra aba.** Antes, nesse momento, a outra aba não ficava sabendo, e o pedido continuava lá como card.
- **Quando uma aba fica conferindo de quem é a sessão (depois de você entrar de novo na outra), o que você decide na outra nesse meio sai da fila dela assim que a conferência termina.** Antes esses pedidos ficavam como card, e o ✕ ali ia pro Waze.

**Foto ampliada**
- **Com o Waze lento, excluir fotos não traz mais de volta uma foto que você já tinha tirado, nem desfaz a aprovação de outra.** Ao tocar na lixeira, o app confere a lista de fotos do local; quando isso demorava mais que os 3 segundos do Desfazer, a exclusão seguinte nesse local devolvia ao Waze a foto que você tinha acabado de excluir, e a foto que você tinha acabado de aprovar voltava a ficar pendente, com a tela mostrando o contrário. Agora a exclusão e a aprovação esperam essa conferência terminar. No dia a dia ela termina bem antes de a janela fechar, e você não espera nada a mais; e se você fecha o app logo depois de tocar na lixeira, a exclusão sai na hora, como antes.
- **A mesma foto excluída na foto ampliada de dois pedidos do mesmo local vai ao Waze uma vez só, e o app não diz mais "Outro editor já tinha excluído 👍" sobre a sua própria exclusão.** E o "Desfazer" da segunda, depois de a primeira já ter tirado a foto do mapa, não traz mais a foto de volta pra tela como se ela ainda estivesse lá.
- **A foto que você aprova num pedido passa a ter a lixeira também na foto ampliada dos outros pedidos do mesmo local.** Antes ela aparecia ali sem a lixeira até você recarregar o app.

**Presença e conversa**
- **Com a internet lenta, a resposta que chega logo depois de você ler uma conversa não aparece mais como "2 mensagens novas".** Ao fechar a conversa, o app avisa o Waze de que você leu; se a resposta chegava antes de o Waze confirmar (até 45 segundos), a pílula 👥 contava junto a mensagem que você já tinha lido.
- **Com leitor de tela, a segunda mensagem que não sai seguida também é anunciada** quando o acesso é renovado sozinho e o seu perfil ainda não chegou. Antes a frase "Não enviada." era escrita de novo igual, sem pausa, e alguns leitores de tela não a repetem.
- **Com leitor de tela, a mensagem que aparecia como "Não enviada, sem sinal." e acaba chegando ao Waze deixa de ser anunciada como não enviada.** A tela já trocava pra "Enviada" quando a confirmação chegava pela conversa, mas o leitor de tela continuava dizendo "Não enviada" a quem percorria a conversa.
- **Uma resposta na conversa não some mais da pílula 👥 quando uma atualização antiga da lista chega atrasada** (raro: com "Minha área", logo depois de abrir o app). Antes a lista mais antiga punha de volta as conversas de antes da resposta, até a próxima atualização.

**"Minha área" e Filtros**
- **Na primeira vez que você abre o app (e depois do "Sair"), quem só edita na América do Norte ou em Israel não vê mais "Tudo limpo! … Confira o país e a região" enquanto o app descobre onde você edita.** A tela segue carregando até a sua fila aparecer, e o leitor de tela não anuncia mais aquele "Tudo limpo!".
- **Se o servidor da região onde você edita não responde quando o app pergunta por você, "Minha área" não é mais desligada.** Antes o app dizia "Seu perfil do Waze não tem área de edição", desligava "Minha área" (e ela continuava desligada nas próximas aberturas) e mostrava "Tudo limpo!" na fila do Brasil; religar ou atualizar repetia a mesma frase até reabrir o app. Agora a tela diz "Falha ao carregar", e o "Tentar de novo" (ou o ↻) pergunta de novo só a esse servidor. Sem "Minha área", o ↻ e o "Verificar novamente" também perguntam de novo, e a fila vai pro país onde você edita assim que ele responde. Vale também quando o acesso é renovado pelo WME com outra conta.
- **Com "Minha área" e uma região escolhida nos Filtros, um erro passageiro de acesso na pergunta pelas suas áreas não deixa mais "Falha ao carregar" na tela.** Antes, logo depois do aviso "Conexão instável — sua sessão continua válida", a tela continuava em "Falha ao carregar … Verifique sua conexão" até você tocar em "Tentar de novo". Agora a fila aparece sozinha, cerca de um segundo depois.

**Entrada e conta**
- **Se você cola os cookies enquanto um link de pareamento (ou um código) ainda está entrando, o app espera esse login terminar.** Se o código entrar, você já está no app e os cookies colados não criam uma segunda entrada; se não entrar, os cookies seguem. Antes as duas entradas davam certo, a segunda trocava a primeira, e uma delas continuava valendo no servidor depois do "Sair".
- **Se você dá "Sair" enquanto a extensão está entrando ou renovando o seu acesso, a entrada que ela traz depois é apagada no servidor.** Antes ela era só ignorada e continuava valendo lá por até 21 dias.
- **Voltar a uma aba com os cookies colados (ou um código digitado) na tela de entrada não faz mais a extensão entrar por cima.** Antes, ao voltar, ela entrava com a conta do WME e o que você estava colando sumia (ou o "Acesso restrito" abria por cima dele).
- **Com o app em duas abas, a aba que caiu na tela de entrada não usa mais, escondido, o acesso da outra.** Isso acontecia quando chegava uma resposta atrasada do "Ver quem está no app", ou ao tocar em "Conectar outro aparelho" enquanto o acesso era renovado — agora aparece "Não deu pra gerar o código". Antes um código era criado com o acesso da outra aba, e o "Sair" de lá fechava o "Colar cookies" desta.
- **O "Sair" dado numa aba agora limpa também a outra aba que tinha caído na tela de entrada**: a fila, o pedido que estava na tela, o rascunho da conversa e o registro de chamadas da conta que saiu não ficam mais guardados nela, e voltar a ela não faz a extensão entrar de novo. O "Colar cookies" que você estiver preenchendo lá continua como está.
- **Quando o app abre sem conseguir falar com o servidor e o sinal volta em menos de um minuto, ele busca o seu perfil logo na volta.** Antes ele só tentava de novo depois de um minuto, no seu próximo gesto: até lá faltavam o seu nome, os recursos de L6, a recusa automática e a lista de quem está no app, e o "Ver quem está no app" desligado sem sinal não chegava ao WME.
- **O "Ver quem está no app" desligado logo depois de entrar, antes de o app saber de quem é a conta, vale pra conta que entrou.** Antes, se o aparelho guardava outra conta, o pedido era jogado fora: o interruptor ficava desligado e você seguia visível no WME.

**Disponível offline**
- **Com o app em duas abas e "Disponível offline" ligado, o pedido que você decidiu numa aba não volta mais como card quando a outra reabre sem sinal.** Antes ele voltava, e decidi-lo de novo mandava uma segunda decisão, diferente, ao Waze.
- **Com "Minha área" ligada, a fila guardada no aparelho abre também quando a internet não responde ou o servidor está fora do ar**, como já abria sem "Minha área". Antes a tela ficava em "Falha ao carregar", e o "Tentar de novo" repetia o mesmo, com a fila preparada no aparelho sem uso. Terminando essa fila sem a internet voltar, a tela diz "Falha ao carregar", e não "Tudo limpo!". O card de foto cuja foto não veio diz "A foto precisa de sinal" e trava ✕ e ✓, como sem "Minha área".
- **Com o app aberto em duas abas, a preparação do "Disponível offline" numa aba não apaga mais o mapa dos pedidos que só a outra tem.** Antes, com o sinal voltando nas duas ao mesmo tempo, parte dos pedidos guardados abria sem mapa sem sinal, com a linha dizendo "Pronto".
- **Quando o sinal volta com decisões esperando envio, a preparação do "Disponível offline" roda uma vez só.** Antes rodava duas vezes seguidas, gastando dados à toa.

**Histórico, conquistas e Ajuda**
- **Uma conquista (ou uma patente nova) que acende com a aba Histórico aberta na sua frente conta como vista.** Antes, depois de fechar, o ponto no botão de Filtros continuava aceso ("conquista nova"), e o toque seguinte em Filtros levava de novo ao Histórico pra mostrar o que você já tinha visto. Com o app aberto em duas abas, a aba que está no fundo não apaga o ponto da outra: a conquista conta como vista quando você volta à aba que a mostra.
- **Os Filtros abertos antes de o seu perfil carregar se atualizam inteiros quando ele chega.** Pelo atalho "Filtros" do ícone do app, ou com a internet lenta, as abas Preferências e Histórico ficavam como estavam até fechar e abrir de novo: o "Permitir desfazer ações" seguia travado com "Disponível depois de você logar e o app carregar seu perfil.", a vitrine de conquistas não mostrava as de nível 6 (o "Curador" e o "Corretor", mesmo já ganhos), e a lista de autores ficava sem o "Rejeitar sozinho os próximos deste autor".
- **O "Ver de novo 'Como funciona'" da Ajuda, aberto logo depois de um ✕ ou ✓, envia a decisão na hora e abre sem a faixa do Desfazer por cima.** Antes, no iPhone SE e com o celular deitado, a faixa cobria o "Entendi", e tocar ali desfazia a decisão por trás do aviso, sem nada ir ao Waze.

**Modo Desenvolvedor**
- **O relatório não confere mais o envio da medição de acesso da Cloudflare como se fosse um arquivo do app.** A triagem dos relatórios feitos no app publicado dizia "o servidor respondeu 405 em 1 arquivo" sem haver problema nenhum. Os relatórios já enviados também são lidos sem ele.
- **A captura automática feita no meio do arraste de um card não acusa mais como "escondido" o número de decisões esperando envio que aparece durante o gesto.** O botão do modo dev só sai de cima dele quando o dedo solta, de propósito.

**Manuais**
- **README (free tier do Cloudflare)**: a conta das leituras do KV diz quanto custam as ações de foto, em vez de "1 por ação" (os números na frase do README, conferidos contra o servidor).

### Ficou pra decisão
- **Sem "Minha área", quando o servidor da região onde você edita não responde, a tela diz "Tudo limpo! … Confira o país e a região"**, embora não tenha chegado resposta. O "Verificar novamente" pergunta de novo, e a fila vai pro país certo quando o servidor responde.
- **O "Falha ao carregar … Verifique sua conexão" aparece também quando quem falhou foi o servidor do Waze**, com a sua conexão boa. Corrigir pede uma frase nova.

## v2026.10.07-03

Décima quarta rodada da auditoria. Depois da v2026.10.07-02, conferida em produção com duas contas, sete auditores revisaram o app de novo. O achado mais grave: com a internet lenta, o app podia travar por inteiro no fim do treino. Os consertos cobrem também a foto ampliada, o "Marcar todos" e o app aberto em duas abas, a presença e a conversa, "Minha área" e os Filtros, a entrada e a conta, o "Disponível offline" e o modo dev.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**Treino**
- **O app não trava mais quando os seus pedidos chegam com o treino aberto.** Com a internet lenta ("Carregando…"), quem abria a Ajuda, tocava em "Praticar" e terminava os exemplos antes de a fila chegar via o app parar de responder por inteiro, sem nem o "Ir para a fila" funcionar. Só fechando o app. Agora o treino segue até você sair, e o "Ir para a fila" traz a sua fila. Pelo teclado, os pedidos que chegam no meio do treino também não tiram mais o foco do ✕ do exemplo.
- **Se outra conta entra no aparelho com o treino aberto, o "Como funciona" não aparece mais quando você sai do treino.** Antes ele abria por cima do primeiro pedido de quem entrou, e pelo teclado o Enter seguinte voltava ao treino.
- **Com o acesso renovado pelo WME durante o treino, o aviso "sua fila continua aqui" só aparece quando a fila continua mesmo.** Se ao sair do treino a fila passa a ser a do país onde você edita, aparece só o "Mostrando a fila de…"; antes os dois apareciam juntos. E quando a fila continua, o aviso agora aparece.
- **No treino, com "Pular guarda o pedido" ligado, o ↑ num pedido que já tem a ⭐ diz que pular não envia nada**, que é o que acontece de verdade nesse pedido. Antes ele dizia que pular daria a ⭐. **O selo "Pular ⭐" do card segue a mesma régua**: num pedido que já tem a estrela, ele diz só "Pular".

**Foto ampliada**
- **Aprovar uma foto logo depois de excluir outra do mesmo local não desfaz mais a aprovação.** Com o Desfazer e o Waze lento, a aprovação saía antes de a exclusão terminar, e a próxima exclusão de foto nesse local devolvia a foto aprovada ao Waze como pendente. Agora a aprovação e a exclusão do mesmo local vão uma de cada vez, e você continua no seu ritmo.
- **Aprovou a foto e, nos 3 segundos do Desfazer, decidiu o mesmo pedido em outra aba? A aprovação não vai mais ao Waze.** Vale a primeira decisão, como no card, e o app avisa "Este pedido já foi decidido em outra aba do navegador." Antes as duas decisões iam pro Waze, e aparecia "Já tratado por outro editor" sobre a sua própria decisão.
- **A foto ampliada não volta mais ao tamanho inteiro sozinha quando o Waze responde.** Com o Desfazer, o zoom de quem aprovava a foto sumia uns 3 segundos depois, e o mesmo acontecia quando terminava a exclusão de outra foto do local. Trocar de foto continua começando do tamanho inteiro.
- **Com leitor de tela e o Desfazer ligado, a exclusão de uma foto (ou o nome corrigido) é anunciada também quando muda a foto ou o card de outro pedido do mesmo local.** Antes ela sumia (ou o nome mudava) sem nada ser dito.
- **Enquanto o Waze não confirma a exclusão de uma foto, o botão de corrigir o nome desse local fica travado.** Antes dava pra começar a corrigir o nome, e a exclusão da última foto fechava a foto ampliada no meio, jogando fora o que você tinha digitado.

**"Marcar todos" e o app aberto em duas abas**
- **O que você marca pelo "Marcar todos", o que a recusa automática rejeita e a foto que você aprova numa aba também saem da fila da outra aba.** Antes só o ✕ e o ✓ do card chegavam à outra aba: lá o pedido continuava como card e, decidido de novo, contava duas vezes no placar e no Histórico, e depois de um "Marcar todos" o ✕ na outra aba ainda ia pro Waze. Agora vale a primeira decisão nesses casos também.
- **Um pedido que você decide em outra aba enquanto o "Marcar todos" ainda está marcando fica de fora do lote**: não vai pro Waze como lido nem conta de novo.
- **Durante o "Marcar todos", o "Restam" desce junto com o "Lidos" a cada parte que o Waze confirma.** Antes, no meio de um lote grande, o que já tinha sido marcado aparecia nos dois números ao mesmo tempo.
- **Quando o "Marcar todos" deixa de fora o pedido que está na tela, o card de baixo e o "Ver +N" mostram a fila de depois do lote.** Antes o card de baixo continuava mostrando um pedido que tinha acabado de ser marcado.
- **O "Rejeitar os N" da folha do autor não conta mais o pedido da tela que você já decidiu em outra aba.** Antes o botão dizia "Rejeitar os 3", saíam 2 e o resultado dizia "2 pedidos".
- **A decisão que a outra aba está enviando aparece nesta como "Enviando" (o ícone girando)**, e não mais como "esperando envio" (o relógio, que quer dizer "parado esperando sinal"). Se a outra aba não terminar o envio em um minuto, o número volta sozinho a dizer "esperando envio".
- **O "Marcar todos" tocado pouco antes da meia-noite, e confirmado pelo Waze depois dela, conta pro "Centurião" do dia em que você tocou**, como o ✓ de um card já contava.

**Presença e conversa**
- **Uma resposta que chega pela conversa logo depois de a lista de quem está no app ser atualizada não aparece mais como "2 mensagens novas".**
- **Com leitor de tela, a mensagem que não foi enviada é anunciada** ("Não enviada, sem sinal." ou "Não enviada.", a mesma frase da tela), e também a conversa (ou as mensagens anteriores) que não carrega. Antes o campo era limpo e nada era dito, como se a mensagem tivesse ido.
- **Pelo teclado, quando a pílula 👥 some com o foco nela, o foco vai pro botão ao lado, o do tema.** Antes ele se perdia.

**"Minha área" e Filtros**
- **Com "Minha área" ligada, se o Waze não responde quando o app pergunta pelas suas áreas na região que você escolheu nos Filtros, a tela diz "Falha ao carregar", e o "Tentar de novo" pergunta de novo.** Antes a busca saía com a área de outra região e a fila vinha vazia, com "Tudo limpo!", até você recarregar o app.
- **Quando o acesso é renovado pelo WME com outra conta que edita em outra região, "Minha área" continua ligada e a fila vai direto pra área dela.** Antes o app dizia "Seu perfil do Waze não tem área de edição", desligava "Minha área" e mostrava "Tudo limpo!" antes de trazer a fila; com a extensão nova, aparecia "Falha ao carregar" por um instante.
- **Numa região cujas áreas o app ainda não conhece, o campo "Área gerenciada" dos Filtros mostra só "Nenhuma".** Antes ele mostrava as áreas de outra região, e escolher uma delas trazia uma fila vazia.

**Entrada e conta**
- **Com o app em duas abas, a aba que estava na tela de entrada não guarda mais nada da conta anterior quando passa a usar a conta com que você entrou na outra.** Antes o rascunho de uma conversa, os códigos de "Conectar outro aparelho" e o registro do modo dev da conta anterior continuavam nela, e o "Ver quem está no app" que a conta anterior tinha desligado podia deixar invisível no WME a conta que entrou.
- **Uma resposta qualquer na aba da tela de entrada não faz mais essa aba usar, escondido, o acesso da outra aba.** Antes, voltar a ela não abria o app, e o "Sair" na outra aba fechava o "Colar cookies" que você estava preenchendo nela.
- **Se você entra colando os cookies, com um código ou com um link de pareamento enquanto a extensão também está entrando, vale a sua entrada.** Antes a extensão podia trocá-la, até por outra conta do WME, e uma das duas entradas continuava valendo no servidor depois do "Sair".
- **Quando a entrada dá certo, o "Colar cookies" ou o "Entrar com um código" que estava aberto fecha, apagando o que tinha sido colado ou digitado.** Antes ele ficava por cima do app, e confirmar ali fazia uma segunda entrada. Pelo teclado, o foco vai ao ✕ do primeiro pedido.

**Disponível offline e o envio das decisões**
- **Quando o sinal volta com decisões esperando envio, o app busca de novo o seu perfil (se ele não tinha carregado) enquanto elas saem.** Antes ele só voltava no seu próximo gesto: até lá faltavam o seu nome no topo, os recursos de L6, a recusa automática e a lista de quem está no app. Do mesmo jeito, o "Ver quem está no app" que você desligou sem sinal passa a valer no WME assim que o sinal volta.
- **No card de foto com "A foto precisa de sinal", arrastar pro lado não acende mais o selo "Lido" ou "Rejeitar"**: soltar ali não decide nada.
- **No iPhone com o app instalado, o número de decisões esperando envio acompanha o cabeçalho também quando a margem de segurança muda depois da abertura** (medido na emulação; sem iPhone pra confirmar).

**Privacidade e textos**
- **Depois do "Sair" (ou quando outra conta entra no aparelho), o campo "Área gerenciada" dos Filtros não guarda mais o nome das suas áreas.**
- **A Ajuda (Privacidade) conta também os pedidos que o app marcou com ⭐**, que ele guarda no aparelho pra não marcar de novo. Eles já eram apagados no "Sair".
- **Em português, o aviso do "Marcar todos" diz "Marcar como lidos os 3 pedidos…"** (era "Marcar como lido os…").

**Modo Desenvolvedor**
- **O relatório e as capturas medem o número de decisões esperando envio e avisam quando ele está escondido** (atrás do botão do modo dev ou do cabeçalho).
- **Ferramentas de leitura do relatório**: num relatório feito sem sinal, a triagem diz "nenhum conferido com o servidor", e não mais "11 arquivos conferidos", e diz por que cada arquivo ficou sem conferir.

### Ficou pra decisão
- **Fechar o pedido que chegou pela conversa não volta à conversa**: pra responder, é preciso abrir a pílula e a pessoa de novo.
- **Enquanto as decisões guardadas saem, o número delas mostra o relógio de "esperando envio"**, e não o giro de "Enviando".
- **Com duas abas e o "Marcar todos", a decisão da outra aba num pedido que este lote já mandou conta nas duas**, e o aviso do fim pode dizer um número menor que o do diálogo sem explicar.
- **O toque no botão de corrigir o nome, travado enquanto a exclusão de uma foto do local não termina, não diz por quê.**

## v2026.10.07-02

Décima terceira rodada da auditoria. Depois da v2026.10.07-01, conferida em produção com duas contas, sete auditores revisaram o app de novo. Os consertos cobrem a recusa automática e o "Marcar todos", o app aberto em duas abas, o treino, a foto ampliada, a presença e a conversa, "Minha área" e os Filtros, a entrada e a conta, o "Disponível offline" e o modo dev.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**Recusa automática e "Marcar todos"**
- **Desligar "Rejeitar sozinho os próximos deste autor" (ou tocar em "Esquecer") enquanto o app ainda está rejeitando os pedidos dele para na hora.** Só termina o que já estava a caminho do Waze; os outros voltam pra fila. Antes, os que faltavam continuavam sendo rejeitados no seu nome, e o autor esquecido voltava pra lista.
- **O "Marcar todos" conta no placar e no Histórico cada parte que o Waze confirma, na hora.** Fechar o app no meio não perde mais o que já foi marcado: antes, um lote de 60 fechado no meio deixava 25 pedidos já marcados no Waze fora do placar e do Histórico.
- **Com "Apenas pedidos não lidos" desmarcado, o "Marcar todos" deixa de fora os pedidos que já estavam lidos.** O aviso diz quantos não lidos ele vai marcar, e o placar e o Histórico contam só esses; os já lidos continuam na fila, pra você rejeitar ou pular. Antes ele os contava como se tivesse acabado de marcá-los.

**O app aberto em duas abas**
- **Um pedido que você já decidiu numa aba sai da fila da outra.** Antes ele continuava lá: decidido de novo, contava duas vezes no placar, no Histórico e na "Mão firme", aparecia "Já tratado por outro editor" sobre a sua própria decisão e, se na primeira aba você tinha marcado como lido, o ✕ na segunda também ia pro Waze. Agora vale a primeira decisão. Se o pedido é o que está na tela, o gesto nele (e o "Aprovar" da foto) não vai ao Waze nem conta, e o app avisa: "Este pedido já foi decidido em outra aba do navegador." O "Marcar todos" e a recusa automática também o deixam de fora.
- **Com "Pular guarda o pedido" ligado, pular o mesmo pedido nas duas abas não manda a ⭐ duas vezes nem conta duas vezes no "Colecionador".**

**Treino**
- **Se outra conta entra no aparelho com o treino aberto (o acesso renovado pelo WME, sem você fazer nada), o treino continua, sem nada da conta anterior.** Antes ele terminava sem aviso, o card da frente virava um pedido de verdade da conta que entrou e o próximo ✕ ia pro Waze no nome dela. Agora os exemplos do treino passam a ser os de quem ainda não tem fila, o aviso "Outra conta entrou neste aparelho" continua, e a fila de quem entrou aparece quando você sai do treino.
- **Saindo do treino pelo ↻ ou pelo "Aplicar" dos Filtros, a fila do país onde você edita vem com o aviso "Mostrando a fila de…".** Antes ele só aparecia pelo "Sair" do treino. Se você escolheu outro país (ou "Minha área") no mesmo "Aplicar", ele não aparece.
- **A explicação do treino ("No modo real, isto enviaria…") sai junto com ele.** Antes ela ficava alguns segundos por cima dos ✕ ↑ ✓ do primeiro pedido de verdade.
- **No treino com poucos pedidos na fila, os exemplos (como a "Padaria Exemplo") não podem mais ser mandados pela conversa, e o card deles não tem mais o ↗.** A conversa mandava o exemplo de verdade pro chat do WME, com um link que não abria nada, e o ↗ abria o WME vazio. Os exemplos feitos dos seus pedidos continuam com o ↗.
- **Pelo teclado, o "Praticar" da Ajuda e o "Entendi" (ou o Esc) do "Como funciona" levam o foco ao ✕ do primeiro card**, também quando o "Como funciona" aparece sozinho na primeira vez. Antes o foco ia pro botão da Ajuda, no topo, e o Enter seguinte abria a Ajuda de novo.

**Foto ampliada**
- **Desfazer a exclusão da foto denunciada (🚩) depois de fechar e reabrir a foto devolve o 🚩 a ela.** Antes ela voltava com o ✨ de "foto nova", e o leitor de tela dizia "Foto nova proposta neste pedido". O mesmo quando o Waze recusava a exclusão.
- **Com o Desfazer, excluir duas fotos do mesmo local, uma logo depois da outra, não traz mais uma delas de volta pro mapa.** Com o Waze lento, a segunda saía junto e uma das duas exclusões era desfeita no Waze, com a tela mostrando as duas fora. Agora a segunda espera a resposta da primeira; você continua excluindo no seu ritmo.
- **Aprovar uma foto com o Desfazer, fechar e reabrir a foto antes de o Waze responder não mostra mais o ✨ nem o "Aprovar" de novo.** Antes o "Aprovar" e a lixeira apareciam no mesmo canto, e o toque no "Aprovar" não fazia nada. Agora aparece só a lixeira.
- **Com leitor de tela e sem o Desfazer, a exclusão de uma foto (ou o nome corrigido) é anunciada também quando você abriu a foto de outro pedido do mesmo local antes de o Waze responder.** Antes a foto sumia da tela aberta sem nada ser dito.

**Presença e conversa**
- **Uma mensagem que chega com a conversa aberta enquanto o app está em segundo plano conta como vista quando você volta.** Se o aviso de leitura falhava na volta, ela aparecia como "1 mensagem nova" e o aviso não saía mais, nem com o Waze de volta: quem mandou nunca via "Lida".
- **No iPhone, quando o celular não avisa que a rede voltou, as suas ações no app religam a conversa em tempo real** (o acesso a ela é pedido de novo no máximo uma vez a cada 5 minutos), e a reconexão de cada 6 minutos não para mais achando que não há rede.
- **Uma resposta que chega logo depois de você ler a conversa não aparece mais como "2 mensagens novas"** com o Waze lento.
- **Com o app aberto em duas abas e o Waze lento, o aviso de que você leu uma mensagem sai uma vez só também enquanto uma aba ainda o está mandando.**
- **Um aviso de leitura que ficou pendente desde a v2026.10.06-01 não marca mais como lida uma mensagem nova que você não viu.**

**"Minha área" e Filtros**
- **Com "Minha área" ligada, tocar em ↻ ou em "Aplicar" logo ao abrir o app não desliga mais "Minha área" de quem edita só na América do Norte (ou em Israel).** A busca espera o app conferir as suas áreas no servidor onde você edita. Antes, o toque nesse meio dizia "Seu perfil do Waze não tem área de edição", mostrava "Tudo limpo!" e depois levava você à fila do país sem avisar. E mudar "Minha área" nesse meio deixa o aviso certo.
- **Com "Minha área" ligada, escolher outra região nos Filtros busca a sua área naquela região** (o app pergunta ao Waze, uma vez, quais são as suas áreas lá). Antes ele usava a área da outra região, e a fila vinha vazia com "Tudo limpo!".
- **O campo "Área gerenciada" dos Filtros mostra as áreas da região escolhida.** O Waze guarda as áreas gerenciadas separadas por região; quem edita só na América do Norte via só "Nenhuma" depois de o app levá-lo pra lá.

**Entrada e conta**
- **Voltando a uma aba que tinha ficado na tela de entrada depois de entrar por outra aba, ela já abre com a sua entrada**, em todo navegador. Se você estava colando o cookies.txt ou digitando um código nela, ela não mexe no que você digitava.
- **Um link de pareamento vencido (o QR de ontem), aberto sem estar conectado, não para mais no "Código inválido"**: se você usa a extensão e está logado no WME, o app entra por ela, como numa abertura comum. O aviso do código inválido continua.
- **Pelo teclado: quando a extensão (ou a sua entrada em outra aba) faz você entrar sozinho, o foco que estava na tela de entrada vai ao ✕ do primeiro pedido.** Antes ele se perdia.

**Disponível offline e o envio das decisões**
- **O card de foto com "A foto precisa de sinal" sai do aviso quando o sinal volta, mesmo que você tenha tentado arrastá-lo.** Antes ele ficava preso no aviso até você pular ou recarregar.
- **Com a internet ruim e uma decisão esperando envio, o card de foto sai do aviso assim que o app confirma que a rede funciona**, também quando isso acontece enquanto as decisões guardadas estão saindo.
- **No iPhone, com o app instalado na tela de início, o número de decisões esperando envio aparece de novo.** Ele ficava escondido atrás do cabeçalho; agora fica logo abaixo dele. Nos outros aparelhos ele não mudou de lugar.
- **No treino, desligar e religar o "Disponível offline" não diz mais que há pedidos guardados quando não há.**

**Histórico e conquistas**
- **A condição da conquista "Poliglota" agora diz o que conta: "tratar pedidos em 2 idiomas".** Dizia "usar o app em 2 idiomas", mas trocar o idioma e olhar os Filtros nunca contou.

**Modo Desenvolvedor**
- **No computador, no tablet e com o celular deitado, o botão do modo dev não atravessa mais a tela a cada decisão.** Ele só sai do canto quando há decisão de fato esperando envio, e não muda de canto enquanto você arrasta um card.
- **Quando outra conta entra no aparelho, o diagnóstico de quem entrou guarda o próprio login e a abertura dele**; sai só o que era da conta anterior.
- **O diário do diagnóstico não diz mais que a fila de saída abriu quando a recusa automática esbarra numa conferência da sessão**, e o diagnóstico feito no treino só diz que a recusa automática vai rodar quando você sair dele se algum autor com ela ligada tem pedido na sua fila.
- **Ferramentas de leitura do relatório**: a tela reconstruída a partir de um relatório feito no treino diz quantos pedidos da fila guardada abrem quando você sai dele, e a remontagem das capturas aceita uma pasta de saída relativa.

### Documentação
- **O manual de instalação diz que a aprovação de foto só apaga a lista guardada da lixeira tocada na mesma sessão** de quem aprova, e não por qualquer pessoa.

### Ficou pra decisão
- **O voltar do celular no meio do treino sai do app**, em vez de sair só do treino.
- **A recusa automática que você desliga no meio para calada**: os pedidos que faltavam voltam pra fila sem aviso. Uma frase seria texto novo.
- **"Seu perfil do Waze não tem área de edição" ainda aparece pra quem escolhe à mão uma região onde não tem área, tendo área noutra.** A frase honesta ("nesta região") seria texto novo.
- **Duas janelas do navegador lado a lado**: a que estava na tela de entrada só adota a sua entrada quando você volta a ela (troca de aba ou de app), não quando você só clica nela.
- **A ⭐ que a outra aba pôs não aparece no card já desenhado nesta** (a estrela não é mais mandada de novo).

## v2026.10.07-01

Décima segunda rodada da auditoria. Depois da v2026.10.06-01, conferida em produção com duas contas, sete auditores revisaram o app de novo, com atenção às costuras entre os consertos da rodada anterior, que são feitos em paralelo e juntados depois. Os consertos cobrem o treino, a fila de saída, a foto ampliada, o "Disponível offline" e o modo dev, a presença e a conversa, os Filtros e "Minha área", a conta em duas abas, e a extensão.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**Treino**
- **Se o app descobre, com o treino aberto, que a sua fila precisa mudar, o treino continua.** Isso vale quando você edita em outro país, quando a área salva no filtro não é mais sua, ou quando "Minha área" esperava o seu perfil chegar. Antes o treino terminava sem aviso: a faixa "nada é enviado ao Waze" sumia, o card da frente virava um pedido de verdade e o próximo ✕ ia pro Waze no seu nome. Agora a fila certa aparece quando você sai do treino, com o aviso "Mostrando a fila de…" quando o país muda.
- **No treino, a folha do autor (o "✕ N" vermelho no card) não oferece mais o que mudaria algo de verdade.** Ligar "Rejeitar sozinho os próximos deste autor" durante o treino ligava a recusa de verdade: ao sair do treino, os pedidos daquele autor iam ao Waze como rejeitados, no seu nome. Agora, no treino, a folha mostra só o que o "✕ N" quer dizer e o "Ver os N primeiro"; o "Rejeitar os N", a recusa automática e o "Esquecer" ficam pra fora dele.
- **Os avisos que chegam enquanto você está no treino não somem mais no seu próximo gesto.** O resultado do "Rejeitar os N" ("2 rejeitados", "1 não deu certo"), o "Não deu pra excluir a foto" e o "Acesso renovado pelo WME" sumiam no primeiro ✕, ✓ ou ↑ do treino, um segundo depois de aparecer. Agora eles ficam o tempo de sempre; só a explicação do treino é trocada a cada gesto.
- **"Praticar" e "Quero treinar antes" enquanto o "Marcar todos" ou a aprovação de uma foto ainda está a caminho do Waze dizem o que esperar, e a janela fica aberta**, como já acontecia com a renovação do acesso. Antes ela fechava, e o aviso mandava tocar de novo num botão que já não estava na tela.
- **Um pedido que o Waze recusou enquanto você treinava volta, ao sair do treino, com a foto que você excluiu (ou o nome que corrigiu) logo antes de entrar.** Antes ele voltava com a foto que já tinha saído, e a lixeira dizia "Outro editor já tinha excluído". E quando a exclusão não chegava ao Waze, a foto não voltava pra tela e o app não avisava.
- **Se o sinal volta enquanto você treina, os pedidos que você pulou sem sinal voltam quando você sai do treino** (quando a sua fila tinha ficado vazia antes dele). Antes a tela dizia "Tudo limpo!" com eles ainda pendentes. E o sinal voltando no fim do treino não o encerra mais por baixo do "Treino concluído".
- **Pelo teclado, "Quero treinar antes" no "Como funciona" que aparece sozinho na primeira vez leva o foco ao ✕ do primeiro card do treino.** Antes o foco ia pro botão da Ajuda no topo, e o Enter seguinte abria a Ajuda de novo.

**A sua decisão não some nem conta duas vezes**
- **Uma decisão sua que chega ao Waze enquanto as decisões que esperavam envio estão saindo não vai mais de novo ao Waze.** Quando o sinal voltava, o app mandava as decisões guardadas uma por uma, com uma pausa entre elas; um ✕ (ou o "Rejeitar os N") dado nesse meio, que chegava ao Waze durante a pausa, era mandado uma segunda vez logo depois. O placar e o Histórico já contavam certo.
- **Com "Pular guarda o pedido" ligado, pular um pedido que já tem a ⭐ não manda a estrela de novo nem conta outra vez no "Colecionador".** Antes, o mesmo pedido pulado várias vezes (ele volta no "Verificar novamente" e no dia seguinte) contava a cada vez, e dez pulos davam a conquista.

**Foto ampliada**
- **Na foto ampliada, um zoom pequeno demais pra se ver não deixa mais as setas "presas".** Bastava um giro leve na roda do mouse, no trackpad ou um tremor dos dedos na pinça: a seta → arrastava a foto em vez de trocar, o ↓ não fechava, o arraste não trocava e o toque duplo não ampliava. Agora, enquanto a foto não cresce o bastante pra você ver, tudo funciona como no tamanho normal.
- **Desfazer a exclusão da foto denunciada (🚩) com a foto ampliada aberta devolve o 🚩 a ela.** Antes ela voltava sem o selo até você reabrir a foto.
- **Pelo teclado, aprovar a foto do último pedido e fechar a foto enquanto o app ainda busca mais pedidos leva o foco pro "Verificar novamente"**, ou pro pedido novo, se ele chegar. Antes o foco ficava no botão da Ajuda, no topo da página.
- **Pelo teclado e sem o Desfazer: quando você exclui uma foto e vai até o ✕ do card antes de o Waze responder, o foco continua no ✕ quando a resposta chega.** Antes ele pulava pra foto do card, e o Enter seguinte não fazia nada.
- **Com leitor de tela e sem o Desfazer, a exclusão de uma foto e a correção do nome são anunciadas ("Foto excluída", "Renomeado para …") também quando você fecha a foto antes de o Waze responder.** Antes o card mudava sem nada ser dito.
- **Com leitor de tela, desfazer a exclusão de uma foto com a foto aberta diz qual foto voltou pra tela** ("Foto 2 de 3"), como quando você troca de foto.

**"Minha área" e Filtros**
- **Com "Minha área" ligada, quem edita só na América do Norte (ou em Israel) e entra no app num aparelho que estava na região do resto do mundo não ouve mais "Seu perfil do Waze não tem área de edição".** O Waze guarda as áreas de edição separadas por servidor, e o app olhava o servidor errado: desligava "Minha área" e mostrava a fila do país inteiro. Agora ele confere as áreas no servidor onde você edita, leva a fila pra lá e "Minha área" continua ligada. Se você não tem área de edição em servidor nenhum, o aviso continua.
- **Com "Minha área" ligada, quando o app abre com o aviso "Conexão instável — sua sessão continua válida", a sua fila é buscada uma vez só.** Antes saíam duas buscas, e pra quem só edita noutro servidor a primeira ia ao servidor errado: a tela dizia "Tudo limpo! … Confira o país e a região" por um instante antes do primeiro card.
- **A lista de países não é mais buscada de novo quando o app já a tem.** Ir a outra região e voltar nos Filtros, aplicar outra região e reabrir os Filtros, ou o app reconectar a sua sessão não pedem mais a mesma lista ao Waze. Ela vale até você sair do app (ou outra conta entrar).
- **A dica do "📍 Perto de mim" dá a precisão da sua posição como o resto do app dá distâncias**: "±12,3 km" em vez de "±12346 m".
- **Uma distância entre 999,5 m e 1 km aparece como "1 km"** (no card e no mapa), e não mais como "1.000 m".

**Disponível offline**
- **Ligar o "Disponível offline" sem sinal, com o treino aberto, guarda a sua fila no aparelho.** Antes a linha dizia "4 pedidos guardados" e nada era guardado: reabrindo o app sem sinal, a tela dizia que você estava sem sinal.
- **Entrar no treino enquanto o app prepara a fila pra usar sem sinal não faz mais ele preparar os exemplos do treino.** Antes ele dava a sua fila por "Pronto" e apagava do aparelho o mapa dos pedidos que não viraram exemplo.
- **Abrindo o app sem sinal e entrando no treino antes de a sua fila guardada aparecer, as Preferências dizem "Pronto — N pedidos no aparelho"**, como depois de sair do treino. Antes diziam "Sem sinal agora. Vai preparar sozinho…".
- **Com a internet ruim (o celular diz que tem rede, mas nada responde), o card de foto sai do "A foto precisa de sinal" assim que o app confirma que a rede está funcionando, também quando isso acontece antes de o app tentar a foto de novo.** Antes, nesse caso, ✕ e ✓ ficavam travados uns 10 segundos.

**Sair e conta**
- **Abrindo o app numa aba nova enquanto você entra por outra aba, a tela não fica mais em branco.** Se o app estava perguntando à extensão ("Entrando pelo WME…") e você entrou pela outra aba nesse meio, a aba nova ficava só com o cabeçalho, sem nenhum caminho pra entrar, até recarregar. Agora ela abre já com a sua entrada, como se tivesse aberto um instante depois.
- **Numa aba parada na tela de entrada, o "Sair" dado em outra aba não fecha mais o "Colar cookies" nem apaga o que você estava colando.** Depois de voltar a essa aba (no Chrome do computador), ela passava a contar como se tivesse entrado, e o "Sair" da outra a fechava junto, com o aviso "Você saiu em outra aba" — numa aba em que você nem tinha entrado.

**Presença e conversa**
- **Com a conversa aberta, ao sair do modo avião, a resposta da outra pessoa aparece sozinha — mesmo se você só estiver olhando a conversa e o celular não avisar que a rede voltou.** O app tenta de novo em poucos segundos (sem sinal por muito tempo, uma vez por minuto), e um toque na conversa tenta na hora. Antes, ela só aparecia depois da sua próxima ação no app, como um ✕ ou mandar uma mensagem.
- **Uma resposta que chega com a conversa fechada não some mais da "mensagem nova" enquanto o aviso de que você leu a mensagem anterior ainda está a caminho** (com o Waze lento), nem quando esse aviso chega.
- **Quando o aviso de leitura falha ao abrir uma conversa, a mensagem nova que chega depois, e que você ainda não viu, não é mais dada como lida**: ela continua como "mensagem nova", e quem mandou não vê "Lida".
- **Com o app aberto em duas abas, o aviso de que você leu uma mensagem vista sem sinal sai uma vez só.** Antes podiam sair dois.
- **Desligar "Ver quem está no app" com o app aberto em duas abas não manda mais o mesmo pedido ao Waze pelas duas também quando uma delas entrou de novo** (pelo botão do WME ou colando os cookies). Ele sai por uma de cada vez, no máximo uma vez por minuto.
- **Se o celular fecha o app no fundo com o pedido de ficar invisível a caminho, ao abrir o app de novo ele sai na hora**, em vez de esperar um minuto.

**Modo Desenvolvedor**
- **O diagnóstico baixado depois de outra conta entrar no aparelho (ou de "Sair" e entrar de novo sem fechar o app) volta a levar o código do app.** É ele que diz se o seu aparelho está com a versão atual, e a tela remontada a partir do diagnóstico volta a sair com o visual do app. Antes ele levava só 2 dos 11 arquivos.
- **Quando outra conta entra no aparelho, o diagnóstico de quem entrou não leva mais a lista do que a conta anterior pediu ao servidor** (o que era pedido e quando, sem o conteúdo), como já acontecia depois do "Sair".
- **No computador, no tablet e com o celular deitado, o botão do modo dev não fica mais em cima do número de decisões esperando envio.** Ele muda de canto quando o número aparece, e volta quando o número some.
- **Com o app aberto em duas abas, as telas que uma aba registrou e que foram no diagnóstico baixado na outra contam como entregues.** Elas não entram de novo no próximo diagnóstico, e desligar o modo dev na aba que as registrou não avisa mais de registros "não baixados" que já foram.
- **A triagem do relatório diz quando o tempo real da conversa está parado pela falta de rede, e quantas conversas têm o aviso de leitura a caminho**; o diário registra quando ele parou e quando voltou, e por quê.
- **O diagnóstico feito com o treino aberto diz o que está esperando você sair do treino**: a sua fila guardada (do "Disponível offline"), a recusa automática e a fila que o seu perfil mandou refazer. Antes ele dizia "fila real: 0 pedidos", como se a fila tivesse sumido.

**Extensão Waze Places Rapid Access (valem quando a 0.3.4 for publicada)**
- **Com o Waze lento, a extensão não fica mais tentando entrar depois que o app desiste.** Quando você abre o app, volta à aba dele ou a sua sessão cai, o app pede o seu acesso à extensão e espera até 8 segundos. Antes, depois desse tempo o app mostrava a tela de entrada, mas a extensão seguia indo ao Waze no seu nome por até dois minutos, e cada volta à aba abria mais uma tentativa ao lado das outras. Quando uma delas dava certo, o acesso chegava tarde e se perdia, e você continuava na tela de entrada. Agora a extensão desiste antes do app e o avisa, e faz uma tentativa por vez, mesmo com o app aberto em mais de uma aba.

### Documentação
- **O manual de instalação conta todos os apagamentos no banco do Cloudflare (plano grátis)**: além do "Sair" e do código de "Conectar outro aparelho", a aprovação de foto logo depois de tocar na lixeira, a sessão recusada quando o nível ou a área mudam no Waze e a sessão que não abre mais — esta vira uma rajada no dia em que se troca a `ENCRYPTION_KEY`.
- **A extensão 0.3.4** documenta no README o campo `espera` da pergunta do app.

## v2026.10.06-01

Décima primeira rodada da auditoria. Depois da v2026.10.03-01, conferida em produção com duas contas, sete auditores revisaram o app de novo. Eles conferiram os consertos da rodada anterior e as costuras entre eles, porque os lotes são feitos em paralelo e juntados depois. Os consertos cobrem o treino, a foto ampliada, a fila e os lotes, o "Disponível offline" e o modo dev, a presença e a conversa, os Filtros, a conta e o "Sair", e a extensão.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**A sua decisão não some nem conta duas vezes**
- **Se a aprovação de uma foto chegou ao Waze mas a resposta se perdeu ("Erro de conexão"), o "Rejeitar os N", a recusa automática e o "Marcar todos" também não contam mais esse pedido como rejeitado ou lido, nem dizem que ele foi "já tratado por outro editor".** Quem resolveu o pedido foi a sua aprovação: ela conta pro "Curador", e o pedido sai da fila e do "Restam" do mesmo jeito.
- **Quando o app começa a conferir a sua sessão enquanto as decisões que esperavam envio estão saindo, o envio para e espera a conferência terminar.** Antes, um ✕ que o Waze recusava pela sessão podia ir de novo, e as decisões seguintes saíam enquanto a sessão ainda era conferida. Se o sinal cai no meio, o envio também para e continua quando ele voltar.
- **O "Marcar todos" que esbarra numa conferência da sessão não fica mais calado.** Se a sessão está valendo, ele manda de novo e marca os pedidos. Se não deu (ou se a sessão caiu), ele avisa "Erro ao marcar em lote" e os pedidos continuam na fila. Antes ele não marcava, não mandava de novo e não dizia nada.

**Foto ampliada**
- **Na foto ampliada, um movimento mínimo da roda do mouse ou do trackpad não deixa mais as setas "presas" no zoom.** Um toque leve na roda ampliava a foto tão pouco que nem se via, e a seta → passava a arrastar a foto em vez de trocar de foto, e o ↓ não fechava mais. Agora, enquanto a foto não está ampliada de verdade, as setas, o arraste e o toque duplo funcionam como no tamanho normal.
- **Corrigindo o nome enquanto o acesso é conferido, tocar no ✓ "Salvar nome" diz o que esperar**, como o Enter no campo já dizia. Com o campo vazio, o ✓ continua apagado e não diz nada.
- **Pelo teclado, corrigindo o nome, o foco não pula mais pro botão de fechar a foto quando o app trava com ele no ✓**: ele vai pro campo do nome. Antes, o Enter seguinte fechava a foto e jogava fora o nome digitado.
- **Aprovar a foto do último pedido e fechar a foto leva o foco pro "Verificar novamente"**, como decidir o último pedido pelo card, em vez de largá-lo no topo da página.
- **Com leitor de tela e sem o Desfazer, excluir a foto que você acabou de aprovar, quando ela é a única do local, anuncia as duas coisas**: "Foto excluída" e o pedido seguinte (ou "Tudo limpo!"). Antes o aviso da foto apagava o do pedido novo.

**Treino**
- **Uma decisão sua que chega ao Waze enquanto você está no treino não mostra mais, por cima dele, os avisos que aparecem uma vez só.** Era o ✕ (ou o ✓) que ainda estava nos segundos do Desfazer quando você tocou em "Praticar": o aviso "Rejeição enviada ao Waze em seu nome" e o "o Desfazer virou opcional", com confete, apareciam sobre a faixa "nada é enviado ao Waze" e não voltavam mais. Agora eles aparecem na sua próxima decisão fora do treino.
- **O resultado do "Rejeitar os N" que chega com o treino aberto aparece num aviso curto**, em vez de abrir por cima do treino a folha "Foram pro Waze no seu nome".
- **A recusa automática não deixa mais pedidos do autor marcado na sua fila quando você entra no treino no meio dela.** Se chegavam mais pedidos dele enquanto ela rodava e ela terminava com o treino aberto, esses pedidos voltavam como card. Agora eles são rejeitados quando você sai do treino.
- **Se a sessão cair e voltar com o treino aberto, a foto que você excluiu (ou o nome que corrigiu) logo antes de entrar no treino tem o desfecho certo quando você sai dele.** Se o Waze confirmou, a foto sai (e o nome muda) também nos outros pedidos do mesmo local; se não chegou ao Waze, ela volta pra tela e o app avisa "Não deu pra excluir a foto" (ou "Não deu pra renomear"). Antes, a lixeira oferecia de novo a foto já excluída e dizia "Outro editor já tinha excluído", ou a tela mostrava uma exclusão que não tinha acontecido.
- **Abrindo o app sem sinal, se você entra no treino antes de a sua fila guardada aparecer, os pedidos de verdade não aparecem mais como exemplos do treino**, e ao sair do treino a sua fila guardada está lá. Antes, ao sair, a tela dizia que você estava sem sinal, e a fila só voltava com "Tentar de novo".
- **"Praticar" e "Quero treinar antes" enquanto o seu acesso está sendo renovado dizem o que esperar** ("Espere a conferência da sessão terminar e toque de novo.") e a janela fica aberta. Antes ela fechava e nada acontecia.
- **Pelo teclado, "Ir para a fila" e o Esc no fim do treino levam o foco ao ✕ do card** (ou ao "Verificar novamente", com a fila vazia), em vez do botão da Ajuda no topo. **E "Quero treinar antes" leva o foco ao ✕ do primeiro card do treino**, em vez de perdê-lo.

**Sair e conta**
- **Com o app aberto em duas abas e uma delas tendo entrado de novo (pelo botão do WME ou colando os cookies), o "Sair" agora encerra as duas entradas.** Antes uma delas continuava valendo no servidor por até 21 dias.
- **O Resumo do mês não aparece mais depois de "Sair".** Se você saía (até por outra aba) enquanto ele era preparado, ele abria sobre a tela de entrada, com o seu nome e os seus números.
- **Depois de "Sair", ou quando outra conta entra no lugar da sua, o seu Histórico não fica mais escondido na página** (a patente, os totais e o botão do Resumo).
- **O aviso de quando a limpeza no servidor não termina, ao sair do app, não diz mais "(sem conexão)".** Ele aparece também quando o servidor responde com erro e a sua rede está boa. O resto continua: os seus dados saíram do aparelho, e a limpeza no servidor acontece sozinha em até 21 dias.
- **Entrando pelo arquivo cookies.txt pelo teclado, o foco vai pro ✕ do primeiro card**, como no colar e no código.

**Presença e conversa**
- **Ao sair do modo avião, as mensagens da conversa voltam a chegar na hora, mesmo quando o celular não avisa que a rede voltou** (o caso do iPhone). Antes, com a conversa aberta, a resposta da outra pessoa só aparecia depois de você trocar de app e voltar, ou aplicar os Filtros.
- **Voltar pro app logo depois de um ✕ não trava mais a lista de quem está no app.** Com o sinal fraco, ela podia ficar parada, e tocar no ícone de quem está no app não fazia nada até reabrir o app.
- **A mensagem que você viu sem sinal não volta mais como "1 mensagem nova" quando você fecha e reabre o app.** O app guarda que você a leu e avisa o Waze na próxima vez que abrir com sinal.
- **A mensagem que você viu também não volta como "1 mensagem nova" enquanto o aviso de leitura está a caminho** (Waze lento), nem quando esse aviso falha.
- **Trocar de app e voltar logo, com uma mensagem nova na tela, não manda mais ao Waze dois avisos de que você leu.**
- **Com o app aberto em duas abas, desligar "Ver quem está no app" não manda mais o mesmo pedido ao Waze pelas duas abas** (com o sinal fraco ou com o Waze fora). Ele sai por uma de cada vez, no máximo uma vez por minuto.

**"Minha área"**
- **Com "Minha área" ligada, a lista de quem está no app é a do país da sua área, o mesmo em que os outros veem você** (se você edita um país só). Antes você aparecia pra quem usa o país da área, mas via quem usa o país escolhido no filtro, com o nome dele em cima da lista.
- **Com "Minha área" ligada, quem edita só na América do Norte (ou em Israel) e entra no app num aparelho que estava na região do resto do mundo — por exemplo, depois de outra pessoa usar o app nele — passa a ver a fila da sua área.** Antes o app procurava a área no servidor do resto do mundo, onde ela não está. "Minha área" continua ligada.
- **Com "Minha área" ligada, o Histórico registra o país da sua área também quando o app abre com o aviso "Conexão instável — sua sessão continua válida".** Antes, nesse caso, as decisões entravam no Histórico sem o país até você reabrir o app (e não contavam pro "Andarilho" e o "Viajante").

**Filtros**
- **Abrir os Filtros logo que o app abre (pelo atalho "Filtros" do ícone do app, ou com a rede lenta) não busca mais a lista de países duas vezes.** E o campo País não fica mais em "Lista não carregou" quando a lista chegou pela abertura do app.

**Disponível offline**
- **Com o sinal de volta, o card de foto sai do "A foto precisa de sinal" assim que o app confirma que a rede está funcionando**, mesmo se a foto ainda não respondeu. Antes ele podia ficar travado enquanto o pedido da foto não terminava. E se a foto não responder em 10 segundos, o app confere se a rede está funcionando e, se estiver, solta o card.
- **Pelo teclado, quando o sinal volta e o card de foto é refeito, o foco continua no ↑** (ou vai pro ✕, se o ↑ não puder recebê-lo), em vez de se perder no topo da página.
- **Com o treino aberto, a linha do "Disponível offline" (nas Preferências) conta os pedidos da sua fila**, e não os exemplos do treino. Antes ela dizia "Pronto — 30 pedidos no aparelho" com 40 guardados.

**Modo Desenvolvedor**
- **Depois de baixar o diagnóstico, as telas que o app registra sozinho (um erro, uma busca que falhou) voltam a entrar no próximo diagnóstico.** Com 12 telas já baixadas, a tela nova era a que saía, e não ia nem pro aparelho nem pro relatório. Agora sai primeiro a tela mais antiga que já foi baixada.
- **As telas que você registra não somem mais quando o app é aberto várias vezes antes de você baixar o diagnóstico.** No Android, cada volta ao app conta como uma abertura nova, e na sexta as telas da primeira saíam sem aviso. Agora uma abertura com tela sua fica guardada até você baixar (ou por 24 horas).
- **No diagnóstico, uma aba aberta junto com esta e fechada antes de você baixar aparece como outra aba**, e não como uma vez anterior em que o app foi fechado e aberto de novo.
- **O diagnóstico feito com o treino aberto diz isso, e leva a sua fila de verdade**, que o treino guarda enquanto mostra os exemplos. E ele não acusa mais "pedido decidido de volta na fila" quando a outra aba decide um pedido enquanto esta está no treino.
- **O relatório do modo dev não leva mais fotos de pedidos nem a foto de perfil da conta anterior.** Uma foto que ainda estava chegando na hora do "Sair" voltava pra lista do relatório, e a troca de conta não limpava essa lista.
- **O relatório do modo dev não leva mais o que você estava enviando na hora do "Sair".** Uma decisão que ainda esperava a resposta do servidor era registrada depois, com o pedido e a posição do card, no relatório de quem usasse a página em seguida.

**Extensão Waze Places Rapid Access (valem quando a 0.3.3 for publicada)**
- **Com o Waze lento, o ACESSAR não abre mais a aba do app depois de avisar que a extensão não respondeu.** O login pelo botão agora desiste de vez em 40 segundos, contando todas as tentativas, e o botão volta com o aviso do que aconteceu: "O Waze não respondeu como esperado" ou "Não foi possível falar com o Waze Places". Antes, o botão voltava aos 45 segundos dizendo que a extensão não tinha respondido, o login continuava por trás e a aba do app abria logo depois; quem tocava de novo, como o aviso pedia, ficava com duas abas.

### Ficou pra decisão
- **Dois botões da foto ampliada travados sem dizer por quê**: o "Aprovar", com a exclusão de outra foto ainda indo pro Waze, e a pílula do nome, com um nome corrigido ainda indo. As outras travas já respondem ao toque; uma frase pra cada seria texto novo.
- **A frase da aprovação que chegou ao Waze sem resposta** (da versão anterior) vale agora também no "Rejeitar os N" e no "Marcar todos", que passaram a reconhecê-la.

---

## v2026.10.03-01

Décima rodada da auditoria. Sete auditores revisaram o app de novo depois da v2026.10.02-01, conferindo os consertos da rodada anterior e as costuras entre eles (os lotes são feitos em paralelo e juntados depois). Os consertos cobrem a conta e as duas abas, a fila e o fim da fila, a foto e o mapa ampliados, o "Disponível offline" e o modo dev, a presença e a conversa, os filtros e o país, o treino, o "Como funciona" e o Desfazer, os textos e a extensão.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**O app aberto em duas abas**
- **Com duas abas da mesma conta, entrar de novo numa delas não desliga mais, sem aviso, a recusa automática da outra.**
- **Quando outra conta entra noutra aba e esta aba fica conferindo de quem é a sessão, a decisão que esperava o Desfazer volta como card**, e nada do que estava saindo vai pro Histórico, pro placar ou pra lista de autores da outra conta.
- **Nessa conferência, o "Marcar todos" também espera, como o card.** Antes ele marcava a fila inteira e contava no placar e no Histórico da outra conta.

**Sessão e conta**
- **Quando a sessão cai e volta com OUTRA conta, o app fecha o que a conta anterior tinha aberto** (o QR do "Conectar outro aparelho", a folha do autor e o Histórico) **e cancela os códigos de conexão dela.** O QR que ficava na tela ainda deixava entrar como a conta anterior por alguns minutos.
- **Nessa mesma troca de conta, fechar a foto ampliada não leva mais você pra fora do app** pelo "Entendi" do "Como funciona".
- **Quando a sessão cai e não volta, tocar no card não mostra mais "Sessão expirada"** debaixo do aviso de que a sessão não vale mais.
- **Entrando pelo teclado (colando os cookies ou com o código), o foco vai pro ✕ do primeiro card**; se o colar for recusado, ele volta pro "Colar cookies".
- **"Validando cookies…" sai da tela assim que chega o resultado.**

**A sua decisão não some nem conta duas vezes**
- **Quando o Waze recusa a sua decisão porque a sessão precisa ser conferida, ela não vai mais ao Waze duas vezes seguidas.** O app espera a conferência terminar e só manda de novo se a sessão estiver valendo.

**A fila e o card**
- **Pelo teclado, decidir o último pedido da fila leva o foco pro "Verificar novamente"**, em vez de largá-lo no topo da página. O mesmo vale depois de "Verificar novamente" sem nada novo, de "Rejeitar os N" que leva o resto da fila e de "Tentar de novo" que falha de novo (aí o foco fica no "Tentar de novo"). Com o Desfazer ligado, o foco espera a janela dele acabar: se você desfizer, ele volta pro ✕ do pedido devolvido.
- **Com leitor de tela, o fim da fila é anunciado**: "Tudo limpo!", ou "Fim da fila" quando sobraram pedidos pulados. Antes o app dizia "Novo pedido" a cada card e nada quando a fila acabava.

**Primeira vez**
- **O "Como funciona" da primeira vez não aparece mais por baixo do "Desfazer".** Ele fica esperando quando você abre a Ajuda (ou os Filtros) enquanto a fila carrega. Antes ele aparecia no seu primeiro ✕, com o aviso do "Desfazer" por cima dos botões dele: no iPhone SE e com o celular deitado, tocar em "Entendi" podia desfazer o seu ✕. Agora ele aparece assim que você fecha a Ajuda (ou os Filtros), antes de qualquer pedido. Se você fechou com o voltar do celular, ele aparece quando o "Desfazer" do seu primeiro pedido termina.
- **Pelo teclado, fechar o "Como funciona" devolve o foco ao ✕ do pedido**, e não ao botão da Ajuda.
- **Fechar a foto ampliada depois de aprovar uma foto não tira mais você do app.** Se o "Como funciona" da primeira vez estava esperando, ele aparecia nessa hora, e o "Entendi" (ou o voltar do celular) levava pra página anterior.
- **Abrir "Ver de novo 'Como funciona'" na Ajuda conta como visto**: ele não aparece de novo sozinho logo depois.

**Desfazer**
- **O aviso de que o Desfazer virou opcional só aparece quando o Waze confirma o pedido que completa a conta.** Com duas decisões a caminho (sinal fraco), ele podia aparecer antes da hora. Se a segunda voltava com erro, o interruptor seguia travado ("falta 1") e o desbloqueio de verdade não era mais anunciado.

**Foto e mapa ampliados**
- **Se a aprovação de uma foto chegou ao Waze mas a resposta se perdeu ("Erro de conexão"), rejeitar ou marcar como lido o pedido depois não diz mais "Já tratado por outro editor" nem conta um rejeitado ou um lido.** Quem resolveu o pedido foi a sua aprovação, e ela conta pro "Curador".
- **A foto excluída e o nome corrigido que o Waze confirma enquanto você está no treino chegam também aos outros pedidos do mesmo local.** Antes, ao sair do treino, o outro pedido ainda mostrava a foto excluída e o nome velho, e a lixeira dizia "Outro editor já tinha excluído".
- **Tocar no "Aprovar", na lixeira ou na correção do nome travados agora diz o que esperar**, como os botões do card já diziam.
- **Na foto ampliada, a roda fina do mouse e a pinça lenta no trackpad voltaram a ampliar a partir do tamanho normal.** Antes os movimentos pequenos não saíam do lugar.
- **A dica "Toque duplo amplia…" não volta mais sobre a foto ampliada quando o seu perfil chega com ela aberta** (logo depois de abrir o app, ou quando o acesso é renovado).
- **Pelo teclado, o foco não se perde mais quando as ações da foto ampliada travam** (o acesso sendo renovado, a marcação em lote): ele fica no botão de fechar a foto.
- **Com leitor de tela e sem o Desfazer, excluir a última foto de um local é anunciado** ("Foto excluída"), mesmo com a foto ampliada se fechando sozinha.
- **No mapa ampliado, o "+" no zoom máximo e o "−" no zoom mínimo aparecem apagados**, como os outros botões que não fazem nada naquela hora. Pelo teclado, o foco continua neles.
- **Fechar o mapa ampliado não deixa mais na página o nome do local duplicado e o das entradas, o link do Street View e o mapa da região.** Antes eles ficavam escondidos até depois de "Sair".

**Disponível offline**
- **Com o sinal de volta, o card de uma foto que o Waze tirou do ar não fica mais dizendo que a foto precisa de sinal.** Aberto sem sinal, o card de foto avisa e trava ✕ e ✓, porque sem rede não dá pra saber se a foto existe. Quando o sinal voltava e a foto já não existia, ele seguia travado até você pular. Agora ele mostra "Sem Imagem" e deixa decidir, como o mesmo pedido aberto com sinal.

**Presença e conversa**
- **A mensagem que você viu não volta mais como "1 mensagem nova" enquanto o app não consegue avisar o Waze que você a leu** (sinal ruim, Waze fora). Antes, cada ✕ ou ✓ (e a lista de quem está no app) a trazia de volta, com o balão na pílula, até você fechar uma conversa ou aplicar os Filtros.
- **Quando as mensagens não chegam na hora (sinal ruim), uma mensagem nova que só aparece na lista também deixa a conversa como não lida.** Antes, ao tentar de novo o aviso de leitura da mensagem que você tinha visto, o app marcava também essa, que você não viu: quem mandou via "Lida", e ela sumia da sua contagem.
- **A mensagem que chega com a conversa aberta é marcada como lida mesmo se você trocar de app ou fechar o app logo em seguida.** Antes, saindo do app logo depois de ela chegar, ela ficava como não lida pra quem mandou e voltava como "1 mensagem nova" na próxima abertura.
- **Com o Waze lento, uma conversa que você acabou de ler não volta mais como "1 mensagem nova" depois de algumas decisões seguidas.**
- **Desligar "Ver quem está no app" com o sinal fraco e fechar o app antes de o pedido terminar não deixa mais você aparecendo no mapa do WME**: o app guarda o pedido assim que você desliga e o manda na próxima abertura (ou pela outra aba, se o app estiver aberto em duas).
- **A mensagem que não saiu por falta de rede diz "Não enviada, sem sinal."**, o mesmo termo do resto do app.

**Filtros**
- **Os Filtros abertos antes de o app saber onde você edita (pelo atalho "Filtros" do ícone do app, ou com a rede lenta) passam a mostrar só os países que você pode editar, com o aviso, assim que essa informação chega.** Antes a lista seguia com todos os países, e dava pra aplicar um onde você não edita (a fila vinha vazia). Um país que você já tinha escolhido continua escolhido.
- **Quem edita só na América do Norte (ou em Israel) vê, já na primeira vez, a mesma lista de países de quando reabre o app**: só os que pode editar, com o aviso. Antes, na primeira vez, a lista vinha inteira e dava pra aplicar um país onde a pessoa não edita.
- **Quando a lista de países não carrega (sinal ruim, servidor fora), o campo País diz "Lista não carregou"**, como o de Estado já dizia, e "Aplicar" não mexe no país. Antes o campo ficava em branco. Reabrir os Filtros tenta de novo.
- **Depois de "Sair" e entrar de novo sem fechar o app, os Filtros não mostram mais países da região de antes.** Quem tinha usado a América do Norte via os países de lá debaixo de "ROW", e tocar em "Aplicar" sem mexer em nada deixava a fila vazia.

**Histórico e presença com "Minha área"**
- **Com "Minha área" ligada, o Histórico registra o país da sua área, e não o país escolhido no filtro.** Se você edita um país só, ele é registrado; se edita mais de um, o pedido entra no Histórico sem o país. Antes, com a área num país e o filtro noutro, o trabalho era contado pro país do filtro e podia dar o "Viajante".
- **Com "Minha área" ligada, quem usa o app no país da sua área vê você em "Quem está no app"** (se você edita um país só). Antes você aparecia pra quem usa o país escolhido no filtro.

**Treino**
- **Um ✕ que o Waze recusou enquanto o treino estava aberto volta como o próximo card quando você sai do treino**, com o "Restam" junto. Era o ✕ que ainda estava nos segundos do Desfazer quando você tocou em "Praticar": se o Waze o recusava, ele sumia da fila até a próxima busca e o "Restam" ficava um abaixo. Vale também se a sessão cair e voltar com o treino aberto.
- **A recusa automática que termina com o treino aberto desconta o "Restam" da sua fila.** Antes, ao sair do treino, o "Restam" ainda contava os pedidos que ela tinha rejeitado, e a fila terminava em "Tudo limpo!" com "Restam 3". O pedido que ela não conseguiu rejeitar volta pra sua fila.
- **Se o seu perfil chega com o treino aberto (logo depois de abrir o app), a sua fila volta na ordem que você escolheu e com a recusa automática feita.** Antes, com "Perto de casa", a fila voltava na ordem de data, os pedidos do autor com recusa automática apareciam como card, e os exemplos do treino mudavam de ordem.
- **Trocar só a ordem nos Filtros com o treino aberto vale pra sua fila**: ao sair do treino, ela volta na ordem escolhida. Antes os exemplos do treino mudavam de ordem e a sua fila voltava na ordem antiga, com o filtro dizendo a nova.
- **Se a sessão cair com o treino aberto e voltar com outra conta, a fila dela não começa mais com o "Primeiro os de…" que a conta anterior tinha escolhido.**
- **Pelo teclado, o "Sair" do treino leva o foco ao ✕ do card**, em vez de perdê-lo.

**Modo Desenvolvedor**
- **O botão de registrar a tela não fica mais em cima do número do "Restam"** quando é tocado com um aviso no topo da tela, como o que aparece depois do primeiro ✕. Antes ele ia pro canto de cima e ficava lá depois de o aviso sair, comendo parte do número ("310" parecia "31").
- **As telas que você registra no botão não somem mais por causa das capturas automáticas.** Com o servidor fora, cada "Tentar de novo" registrava duas telas sozinho, e no sexto as suas saíam do relatório e do aparelho, com o número do botão ainda contando-as. Agora sai primeiro a captura automática mais antiga, e o número do botão acompanha cada captura.
- **Com o app aberto em duas abas, ficam guardadas as telas registradas mais recentes, seja qual for a aba.** Antes ficavam as da aba aberta por último, e as da outra, mesmo sendo as mais novas, sumiam sem ir em relatório nenhum.
- **No diagnóstico, a outra aba aberta junto aparece como outra aba**, e não como uma vez anterior em que o app foi fechado e aberto de novo. E o diagnóstico não acusa mais "pedido decidido de volta na fila" quando foi a outra aba que decidiu um pedido que já estava na fila desta.

**Textos**
- **O card de foto sem sinal e a tela da fila sem conexão chamam a falta de conexão de "sinal"**, como as linhas do "Disponível offline": "Ela chega sozinha quando o sinal voltar" e "Você está sem sinal". Antes as duas telas misturavam "sinal", "rede" e "conexão" (em inglês e em espanhol também).
- **O botão de tentar de novo tem um nome só: "Tentar de novo"** (em espanhol, "Intentar de nuevo"). A tela de falha ao carregar dizia "Tentar novamente", e a conversa, "Tentar de novo".

**Extensão Waze Places Rapid Access (valem quando a 0.3.2 for publicada)**
- **O ACESSAR do painel no WME fica travado enquanto o login acontece.** Um toque duplo abria duas abas do app, com duas sessões da mesma conta. Ele volta quando o login termina, dando certo ou não. Se nada responder em 45 segundos, ele volta com o aviso de recarregar a página; antes, podia ficar em "LOGANDO..." pra sempre.
- **O painel não diz mais que, com o login do WME vencido, o botão fica parado em "LOGANDO...".** Nesse caso o botão volta e aparece um aviso dizendo o que fazer, e é isso que o painel diz agora, nas quatro línguas. E o texto do filtro, em português, ganhou os acentos.

### Ficou pra decisão
- **Quando a aprovação de uma foto chegou ao Waze mas a resposta se perdeu**, o ✕ ou o ✓ seguinte agora não diz nada (antes dizia "Já tratado por outro editor"). Uma frase que conte o que aconteceu seria texto novo.
- **Um país que você não edita, escolhido nos Filtros antes de o app saber onde você edita**, hoje continua escolhido (com o aviso, e a fila vem vazia se você aplicar). A alternativa é voltar pro país aplicado.
- **O "Como funciona" da primeira vez, aberto antes de qualquer toque na página**: se o primeiro gesto for o voltar do celular, no Chrome ele sai do app em vez de fechar o diálogo. Consertar muda quando o diálogo aparece.
- **"Intentar de nuevo", no Galaxy Fold, ocupa duas linhas** (nada é cortado e o botão cresce). Caber numa linha mexeria no tamanho do botão.

---
## v2026.10.02-01

Nona rodada da auditoria. Sete auditores revisaram o app de novo depois da v2026.10.01-02, conferindo os consertos da rodada anterior e as costuras entre eles (os lotes são feitos em paralelo e juntados depois). Os consertos cobrem a conta e as duas abas, o pareamento, a fila e o card, a foto e o mapa ampliados, o "Disponível offline", a presença e a conversa, os filtros e a extensão, o treino, o Histórico e as conquistas, e o modo dev.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**O app aberto em duas abas**
- **Uma aba que não conseguiu carregar o seu perfil não segue decidindo quando outra conta entra noutra aba.** Ela confere na hora de quem é a sessão e trava o card até saber; antes o ✕ dela contava no Histórico, no placar e nas conquistas da outra conta.
- **"Duplicar aba" não manda mais de novo a decisão que a aba original estava enviando.**

**Sessão e conta**
- **Depois de "Sair", o app não guarda mais na tela de entrada nomes de outras pessoas.** A lista de autores que você rejeitou, o nome do autor na folha dele, o nome do local e de quem mandou a última foto ampliada e o perfil mostrado no "Acesso restrito" ficavam escondidos na página; agora saem quando cada um fecha e no "Sair".
- **Quando o seu nível ou a sua área deixam de dar acesso ao app, os seus dados saem do aparelho, como no "Sair".** O "Acesso restrito" aparecia ao abrir o app, e o Histórico, a lista de autores e as decisões esperando envio ficavam no aparelho, sem ter como apagar. Agora aparece também "Sessão encerrada e dados apagados."
- **Se a sessão cair e voltar com outra conta, a foto ampliada da conta anterior fecha.** Antes ela ficava aberta por cima da fila nova, com o "Aprovar" à mostra sem funcionar.
- **No celular, tocar no card travado logo depois de a sessão cair não pede mais pra "esperar a conferência"** — esse aviso é só pra quando a extensão está renovando o seu acesso.

**A sua decisão não some nem conta duas vezes**
- **"Marcar todos como lidos" enquanto o app renova o seu acesso agora diz por que não marcou**: pede pra esperar a conferência da sessão e tocar de novo. Antes ele dizia "Marcando 3 como lidos…", não mandava nada e, depois do "Acesso renovado", os pedidos seguiam pendentes.
- **Tocar em "Praticar" com a aprovação de uma foto ainda a caminho não manda mais o seu ✕ antes da hora**: o app pede pra esperar a aprovação terminar, e o "Desfazer" do ✕ continua na tela. Antes o ✕ ia pro Waze na hora, sem chance de desfazer, e o treino nem abria.
- **Com "Pular guarda o pedido" ligado, quando a estrela não é guardada o aviso diz isso**: "Não deu pra guardar o pedido", com o motivo depois (por exemplo "· Erro de conexão"). Antes aparecia só o motivo, sem dizer que era a estrela; e se a sessão caía e voltava sozinha bem nessa hora, a estrela se perdia sem aviso nenhum.

**A fila e o card**
- **O card que aparece por baixo é sempre o próximo de verdade.** Quando chegavam pedidos novos com um card na tela (ou o seu perfil trazia a casa, com "Perto de casa"), a pilha mostrava um pedido e vinha outro.
- **Com a aprovação de uma foto ainda a caminho, o "Ver +N" põe na frente exatamente os pedidos que ele conta**, e a barra "Primeiro os de…" diz o mesmo número. Antes o toque punha também o pedido da foto aprovada, travado no meio, e a barra contava um a mais.
- **A folha do autor aberta no card cuja foto você está aprovando não diz mais "Este é o único dela na fila agora"** quando há outro pedido dele na fila: ela diz quantos há e oferece "Ver os N" e "Rejeitar os N".
- **Enquanto a fila carrega, o "Restam" mostra "…"**: na abertura, no ↻ e com "Minha área" esperando o seu perfil. Antes ele mostrava "0+", que lê como "tudo limpo".
- **Quando a busca falha logo depois do ↻, o "Restam" mostra "—"** junto com "Falha ao carregar", em vez de terminar a contagem em "0+".
- **Quando a recusa automática rejeita todos os pedidos da fila, a tela diz "Você processou todos os pedidos pendentes na fila atual"**, em vez de mandar conferir o país e a região.
- **Pelo teclado, o foco não se perde mais** depois de "Esquecer" na folha do autor (vai pro "Ver +N" do card, ou pro ✕), nem depois de "Verificar novamente" e "Tentar novamente" (vai pro ✕ do card que voltou).
- **Com leitor de tela, o app não repete mais "Novo pedido" quando o mesmo card é redesenhado** (ao excluir uma foto ou desfazer a exclusão). O aviso sai quando o pedido da frente muda.

**Foto e mapa ampliados**
- **Se a sessão cair e voltar sozinha enquanto a aprovação ou a exclusão de uma foto está a caminho, a foto ampliada mostra o resultado quando o Waze responde.** A foto aprovada perde o ✨ e o "Aprovar", e aparece a lixeira. Antes ela continuava como pendente, e tocar "Aprovar" de novo mandava outra aprovação, dizia "Já tratado por outro editor" e o "Restam" descia duas vezes. A foto excluída sai da foto ampliada e dos outros pedidos do mesmo local, e o nome corrigido também chega a eles.
- **Aprovar ou excluir de novo depois de um "Erro de conexão" não diz mais que foi outro editor** quando a primeira tentativa já tinha chegado ao Waze. A foto fica aprovada (com a lixeira) e conta pro "Curador".
- **Na foto ampliada, ampliar e reduzir na mesma medida (roda do mouse ou trackpad) volta exatamente ao tamanho normal.** As setas voltam a trocar de foto (antes andavam pela foto) e o ↓ volta a fechar.
- **Quando o seu perfil chega com a foto ampliada já aberta (logo depois de abrir o app, ou quando o acesso é renovado), o "Aprovar", a lixeira e a correção do nome aparecem na hora**, sem precisar fechar e abrir a foto.
- **Apertar Enter na correção do nome enquanto o acesso está sendo renovado pede pra esperar**, em vez de não fazer nada.
- **Pelo teclado, o foco não se perde mais** ao excluir a última foto de um local (ele vai pro mapa do card) nem ao trocar de foto com o foco no "Aprovar" ou na lixeira (ele vai pra correção do nome).
- **Com leitor de tela, trocar de foto diz qual foto entrou** ("Foto 2 de 3") e se ela é a proposta do pedido. Sem o Desfazer, aprovar, excluir e corrigir o nome dizem que deu certo. A correção do nome é anunciada com o nome do local, e, depois de corrigir, a descrição das fotos usa o nome novo.
- **Fechar a foto ampliada antes de a exclusão terminar não faz mais o app carregar a foto de novo em segundo plano.**

**Disponível offline**
- **O mapa de um pedido que sai da fila e volta é guardado de novo.** Se você pulava um pedido e tocava em ↻ (ou trocava o filtro e voltava ao de antes) em menos de 20 minutos, a preparação contava esse pedido como pronto sem o mapa dele no aparelho. A linha dizia "Pronto" e, sem sinal, o mapa desse card abria vazio.
- **Sem sinal, a linha das Preferências não volta mais a dizer que o mapa e as fotos "chegam quando houver rede" depois de uma atualização cortada no meio.** A cada 20 minutos o app atualiza as fotos guardadas. Se o sinal caía (ou o app era fechado) no meio dessa atualização, a linha esquecia o que já estava no aparelho. Agora ela continua dizendo que você segue com o que está guardado.
- **Com sinal, a foto que o Waze tirou do ar não trava mais o card dizendo que precisa de sinal** quando o servidor do app (ou o do Waze) estava fora do ar na hora de abrir. O card mostra "Sem Imagem" e deixa decidir, como sempre. O aviso de sinal fica pra quando a rede não responde mesmo.

**Presença e conversa**
- **Se o aviso de que você leu uma conversa falhar (sinal ruim, Waze fora), abrir outra conversa não o apaga mais.** O app tenta de novo quando você fecha qualquer conversa ou aplica os Filtros, e a mensagem que você viu não volta como "1 mensagem nova". Se chegar uma mensagem nova da pessoa antes disso, a conversa fica como não lida: o app não avisa que você leu o que ainda não viu.
- **Abrir a lista de quem está no app, ou uma conversa, logo depois de decidir um pedido manda a decisão na hora**, e o "Desfazer" sai da frente. Antes ele ficava por cima da lista, do campo e do "Enviar": o toque no "Enviar" desfazia a decisão em vez de mandar a mensagem.
- **Quando a sessão é renovada sozinha e o seu perfil não chega, a conversa tem saída**: abrir a conversa ou tocar em "Enviar" ou "Tentar de novo" pede o perfil de novo (no máximo uma vez por minuto). E a mensagem que não pôde sair aparece como "Não enviada.", com o "Tentar de novo" — antes o "Enviar" não fazia nada nem dizia nada.
- **Desligar "Ver quem está no app" sem sinal e fechar o app antes de o sinal voltar não deixa mais você aparecendo no mapa do WME**: o app guarda o pedido e o manda quando você abrir de novo, com a mesma conta.
- **Com "Ver quem está no app" desligado e o Waze recusando o pedido de esconder você, o app não mostra mais "Sua sessão continua válida" a cada minuto.** Ele confere a sessão uma vez e segue tentando esconder você em silêncio, no máximo uma vez por minuto.

**Filtros**
- **Ir pra outra região e voltar mostra a mesma lista de países da abertura**: só os que você pode editar, com o aviso. Antes a volta mostrava todos, e dava pra aplicar um país onde você não edita (a fila vinha vazia).
- **Os Filtros não mostram mais outro país no lugar do que está aplicado**, e tocar em "Aplicar" só pra mudar um tipo não troca mais o país sem avisar.
- **Quando a lista de estados não carrega, o aviso cabe no campo nos celulares mais estreitos**: "Lista não carregou". Antes ele saía cortado ("Não deu pra carregar o").
- **"📍 Perto de mim" ficou sem o "(GPS)", nas quatro línguas, e em francês "Résidentiel uniquement" virou "Résidentiel seul".** Nas telas mais estreitas, os dois chegavam à borda do campo dos Filtros, e o Safari cortava o fim.

**Conectar outro aparelho**
- **Com leitor de tela, o "Código expirado" só é anunciado quando nenhum código vale mais.** Com o código pra digitar já pedido, o aviso saía quando o QR vencia — 4 minutos antes de o código vencer.
- **Se o servidor não reconhecer a sua sessão ao gerar o código, o app confere antes de dizer que ela caiu**, e, se caiu mesmo, leva à tela de entrada. Antes dizia "Sessão expirada ou inválida" sem conferir e seguia na fila.
- **O código que chega depois de você fechar a janela ou dar "Sair" é cancelado** e não fica na tela de entrada.

**Extensão Waze Places Rapid Access (valem quando a 0.3.1 for publicada)**
- **O botão ACESSAR do painel no WME deixa entrar quem o app deixa entrar: nível 2 ou mais com Area Manager, ou Staff.** Ele ficava travado pra quem é nível 2 com AM ("Requer Nível 3+") e pra Staff sem AM, que entravam normalmente abrindo o app direto.
- **Quando o login pelo painel falha, o aviso sai inteiro na língua do seu WME e diz o que fazer**: recarregar a página do WME quando o login não é achado, ou tentar de novo quando o Waze não responde. Antes vinha metade em português, e às vezes mandava exportar cookies, que não é o caminho de quem usa a extensão.
- **Entrar pelo ACESSAR do WME agora diz ao app de quem é a conta na hora**, como já acontecia ao abrir o app direto: com outra conta, os dados de quem estava saem antes de o perfil carregar. E o relatório do modo dev passa a contar quanto dura essa sessão.

**Treino**
- **Uma decisão de verdade que chega com o treino aberto conta nas conquistas.** Quem abria o "Praticar" logo depois de um ✕ (ou com decisões esperando sinal pra sair) recebia a resposta do Waze com o treino aberto: o Histórico contava, mas a conquista daquela decisão se perdia. Era o caso do "Detetive" de um duplicado rejeitado e da sequência da "Mão firme". O "Primeiro resumo" baixado com o treino aberto também não contava.
- **No treino, o pedido de foto nova abre na foto que está sendo pedida, com o ✨**, como no modo real. Antes ele abria numa foto antiga do local.
- **"Primeiro os de…" não atravessa mais o treino.** A ordem por autor da sua fila sai da tela durante o treino e volta quando você sai dele. A escolhida no treino não fica na fila real.
- **O "de N na região" não aparece mais embaixo do "Restam" do treino.** Ele falava da sua fila real, não dos exemplos.
- **Trocar o idioma com o treino aberto traduz os exemplos** (o treino da fila vazia).

**Histórico e conquistas**
- **O Histórico registra a decisão no país e no dia em que você decidiu.** Trocar o país nos Filtros logo depois de um ✕ (dentro dos segundos do Desfazer) contava o pedido pro país novo, e dava o "Viajante" sem nenhum pedido daquele país. Vale também pras decisões que esperam sinal pra sair.
- **Com "Minha área" ligada, o Histórico registra só o país**: a busca não usa o estado guardado no filtro.
- **No "Rejeitar os N", o pedido "já tratado por outro editor" conta nas conquistas**, como no ✕ do card.
- **A primeira ação num aparelho novo também ganha a conquista com o ponto de "nova".** Um "Marcar todos" de 10 ou mais como primeira ação dava a "Primeira faxina" sem avisar.

**Desfazer**
- **O aviso de que o Desfazer virou opcional só sai depois que o Waze confirma o pedido que completa a conta.** Antes ele saía no próprio gesto. Se você desfazia, o aviso ficava na tela levando a um interruptor ainda travado ("falta 1"), e o desbloqueio de verdade, um pedido depois, não era mais anunciado.

**Primeira vez, convite de instalar e idioma**
- **O "Como funciona" da primeira vez não abre mais por cima do que você abriu enquanto a fila carregava.** No "Conectar outro aparelho", o QR sumia no meio; nos Filtros, a escolha ainda não aplicada se perdia. Agora ele aparece no pedido seguinte.
- **O convite pra instalar o app aparece só no "Tudo limpo!" de quem terminou a fila.** Ele não aparece mais no "Confira o país e a região", nem no "Fim da fila" com pedidos pulados.
- **Pelo teclado, "Agora não" e "Instalar o aplicativo" não deixam mais o foco perdido**: ele vai pro "Verificar novamente" (ou pro ✕ da Ajuda).
- **Trocar o idioma traduz também o indicador "esperando envio"** (o texto que o leitor de tela anuncia).
- **Fechar o "Acesso restrito" e o "Como funciona" da primeira vez não deixa mais o foco perdido no topo da página**: ele vai pro botão da Ajuda.

**Modo Desenvolvedor**
- **Com o app aberto em duas abas, desligar o modo dev numa aba avisa antes de apagar os registros não baixados da outra.** Antes, o primeiro toque desligava e apagava, sem aviso, as telas registradas na outra aba. Agora o número do botão desta aba passa a contá-las, e o diagnóstico baixado aqui as leva.
- **Baixar o diagnóstico numa aba leva também o que a outra aba registrou, e apaga do aparelho só o que foi no arquivo.** Antes, o download apagava tudo o que estava guardado, inclusive as telas da outra aba que não tinham ido no arquivo.
- **O registro do aparelho não se enche mais com as tentativas de esconder você no WME quando o Waze está fora**: a mesma falha entra uma vez a cada 10 minutos, com o total. E as falhas do aviso de leitura da conversa passam a aparecer nele.

**Textos**
- **As linhas do "Disponível offline" chamam a falta de conexão sempre de "sinal".** Algumas diziam "rede" e outras "sinal", às vezes na mesma linha.

### Ficou pra decisão
- **Os avisos do rodapé por cima do que se toca a seguir**: no treino, o aviso de cada ação cobre ✕ ↑ ✓ no Galaxy Fold e no iPhone SE; com a lista de quem está no app ou uma conversa aberta, ele cobre o campo e o "Enviar". Há mockups de três saídas pro treino (o texto inteiro na faixa, um texto curto na faixa, ou o aviso subir acima dos botões) e de uma pra conversa (o aviso logo acima da folha).
- **O VOLTAR do aparelho com o nome em edição, na foto ampliada**, fecha a foto e perde o nome digitado. O jeito seguro de fazê-lo só sair da edição é a edição ter uma entrada própria no histórico do navegador.
- **A dica sob o país nos Filtros**, quando o país aplicado não está entre os que você edita, hoje some; uma frase própria seria texto novo.

---
## v2026.10.01-02

Oitava rodada da auditoria. Seis auditores revisaram o app de novo depois da v2026.10.01-01, conferindo os consertos da rodada anterior e as costuras entre eles (os lotes são feitos em paralelo e juntados depois). Os consertos cobrem o app aberto em duas abas e a sessão, a fila e as decisões, o card, a foto e o mapa ampliados, o "Disponível offline", a presença e a conversa, os filtros, o pareamento, o modo dev e os textos.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**O app aberto em duas abas**
- **Uma decisão que uma aba está mandando não sai de novo pela outra.** Abrir a segunda aba (ou decidir algo nela) enquanto a primeira esperava a resposta do Waze mandava a mesma decisão duas vezes: o Histórico a contava em dobro, ou dizia "Já tratado por outro editor" sobre uma decisão sua. Vale pro ✕, pro ✓ e pro "Rejeitar os N".
- **"Sair" numa aba não deixa mais a outra mandar o que estava pendente nela.** Uma foto aprovada ainda na janela do Desfazer e o aviso de que você leu a conversa aberta iam pro Waze com a sessão de quem saiu — e, se outra conta tinha entrado, a conquista da foto ficava com ela.
- **Trocar a região ou o país numa aba não muda mais o da outra.** O ✕ dado na outra aba ia pro servidor da região nova, voltava como "Já tratado por outro editor" e o pedido seguia pendente; e a fila seguinte dela vinha do país da primeira.
- **O "esperando envio" some das duas abas quando a decisão sai por uma delas.**
- **O aviso do "Sair" não conta mais como perdida a decisão que já está a caminho do Waze** — ela chega.

**Sessão e conta**
- **Quando a sessão cai e volta sozinha, a fila em "📍 Perto de mim" continua na ordem da sua posição.** Antes ela passava pra ordem de data sem aviso, logo abaixo do "sua fila continua aqui".
- **Quem entra num aparelho depois de outra conta não herda a área gerenciada dela no filtro.**
- **Depois de "Sair", o leitor de tela não guarda mais o nome do último pedido.**
- **Uma falha do Waze na hora de abrir o app não faz mais a sessão ficar com o cookie velho naquele dia.** Se a primeira resposta do Waze falhasse, o app deixava de guardar a troca de cookie das outras até a hora seguinte — e quem usa o app menos de uma hora por dia ficava o dia todo com o cookie antigo, o que vence primeiro.

**A sua decisão não some nem conta duas vezes**
- **"Rejeitar os N" deixa de fora o pedido cuja foto você está aprovando**, e ele também sai do número do botão e do "Ver +N". Antes, a foto que você aprovou podia sair rejeitada no Waze.
- **Se a sessão cair e voltar sozinha com a aprovação de uma foto ainda a caminho, o card desse pedido fica travado até o Waze responder, e sai da fila quando a aprovação valeu** (o "Restam" desce junto). Antes ele voltava destravado: dava pra rejeitá-lo nesse meio, e o placar e a contagem do autor registravam a rejeição de uma foto que você tinha aprovado.
- **O treino não começa enquanto a aprovação de uma foto ainda está a caminho**: o app pede pra esperar ela terminar e tocar de novo. Antes, ao sair do treino, o pedido aprovado voltava como card e dava pra rejeitá-lo.
- **Com "Primeiro os de…" ligado, o pedido que o Waze recusou volta depois dos pedidos desse autor**, em vez de entrar no meio deles e desligar a barra.

**O card**
- **No computador, Alt, ⌘ ou Ctrl com as setas não decidem mais o pedido.** Alt+← e ⌘+← são o Voltar do navegador e rejeitavam o pedido da tela; Alt+→ e ⌘+→ (o Avançar) o marcavam como lido, e Alt+↑ e ⌘+↑ o pulavam. Na foto e no mapa ampliados, eles trocavam de foto ou moviam o mapa. Agora esses atalhos ficam com o navegador. As setas sozinhas seguem decidindo, e Ctrl+Z (⌘+Z) segue desfazendo.
- **Enquanto a extensão renova o seu acesso, tocar no card travado pede pra esperar a conferência da sessão**, em vez de dizer "Sessão expirada" segundos antes do "Acesso renovado".
- **A barra "Primeiro os de…" acompanha a fila**: quando chegam mais pedidos do autor, o "N de M" muda junto com o "Ver +N".
- **O "Restam" não fica mais mostrando um número velho** quando muda logo depois de uma contagem (por exemplo, a fila acabando de carregar e você tratando um pedido).
- **Pelo teclado, quando uma espera curta termina (a conferência da sessão, por exemplo), o foco volta ao botão do card em que estava**, em vez de se perder.
- **Pelo teclado, o foco não se perde mais no "Ver +N" e no "✕ N" quando a fila muda por baixo do card**, nem depois do "Rejeitar os N": ele vai pro ✕ do card que fica.
- **Pelo teclado, "Ver os N" na folha do autor leva o foco pra barra "Primeiro os de…"**, como o Enter no "Ver +N", em vez de se perder.

**Foto e mapa ampliados**
- **Aprovar ou excluir uma foto quando o sinal falha bem na hora da resposta não diz mais que foi outro editor.** O app manda de novo e o Waze responde que já está feito — por você: a foto aprovada fica aprovada (com a lixeira), conta pro "Curador", e não aparece "Já tratado por outro editor" nem "Outro editor já tinha excluído".
- **Com a foto ou o mapa ampliados abertos, Ctrl (ou ⌘) com + e − volta a ampliar e reduzir a página**, como no resto do app. Antes quem ampliava era a foto ou o mapa.
- **Na foto ampliada pelo teclado (+), as setas andam pela foto, como no mapa**, em vez de trocar de foto e desfazer o zoom. Sem zoom, ← e → continuam trocando de foto.
- **Pelo teclado, o foco fica na foto do card quando uma aprovação ou exclusão termina depois de você fechar a foto, e quando você desfaz uma delas na tela do card** (com Enter no "Desfazer" ou com a tecla z). Antes ele se perdia, e o Tab recomeçava do topo da página.

**Disponível offline**
- **Uma foto que o Waze tirou do ar não deixa mais a preparação "pela metade" pra sempre.** Quando ela era a do último pedido, a linha das Preferências ficava em "Faltou parte", o app preparava tudo de novo a cada decisão e, sem sinal, os cards de foto abriam sem a foto. E quando a preparação fica mesmo pela metade (o sinal caiu no meio), a volta do sinal baixa só o que faltou.
- **Trocar o filtro sem sinal não apaga mais os pedidos guardados.** De volta ao filtro de antes, o "Tentar novamente" (ou abrir o app de novo) traz os pedidos guardados.
- **Com o sinal que não anda, o card de foto cuja foto não veio trava o ✕ e o ✓ e avisa que a foto precisa de sinal**, como no modo avião. Antes ele mostrava "Sem Imagem" e deixava decidir a foto sem vê-la.
- **Sem sinal, a linha das Preferências não diz mais que o mapa e as fotos "chegam quando houver rede" quando eles já estão no aparelho.** Até uma hora depois da última preparação completa ela diz que você segue com o que está guardado; depois, que o mapa está no aparelho e só as fotos dependem de sinal.
- **A linha das Preferências só diz "Pronto" quando a preparação cobriu os pedidos guardados de agora.** Com um pedido novo trazido depois (ou durante) a preparação, e ela pela metade ou sem começar, a linha dizia "Pronto" por até uma hora, inclusive sem sinal e com o app reaberto. Agora diz "N pedidos guardados. O mapa e as fotos chegam quando houver rede." (sem sinal) ou "Ainda não preparado." (com sinal).
- **Com sinal, os pedidos novos que a preparação não cobriu são preparados no próximo gatilho**, baixando só o que falta: abrir os Filtros, a próxima resposta do servidor ou a rede voltando. Antes esperavam a janela de 20 minutos virar, e quem saísse do sinal nesse meio ficava com os cards novos sem mapa nem foto.

**Presença e conversa**
- **Quem manda uma mensagem bem na hora em que a outra pessoa abre a conversa agora vê o "Lida".** E quem leu não recebe mais aquela mensagem de volta como "1 mensagem nova".
- **Se a sessão cair e for renovada sozinha bem quando você abre uma conversa, as suas mensagens não aparecem mais do lado da outra pessoa.** A conversa espera um instante e carrega certa.
- **Abrir e fechar uma conversa enquanto a lista ainda carregava não acende mais "1 mensagem nova"** de uma mensagem que você já leu.
- **Se o aviso de que você leu a mensagem falhar (sinal ruim, Waze fora), o app tenta de novo ao fechar a conversa**, em vez de deixá-la como não lida.
- **Com a sua internet funcionando e o servidor fora do ar, a mensagem que não sai diz "Não enviada."**, não mais "sem conexão". Nesse caso, o app também deixa de repetir pedidos a cada vez que você volta pra ele.
- **Pelo teclado, tirar o pedido preso da mensagem (o ✕) deixa o foco no botão de prender o pedido**, em vez de mandá-lo pro começo da página.
- **Desligar "Ver quem está no app" bem na hora em que a sessão é renovada agora some do mapa do WME.** Antes, nesse caso, você continuava aparecendo lá.

**Filtros e "Perto de mim"**
- **Uma área gerenciada que não está mais no seu perfil sai do filtro.** Antes ela continuava filtrando a fila enquanto os Filtros mostravam "Nenhuma", até você tocar "Aplicar".
- **Trocar a região nos Filtros várias vezes seguidas não troca mais o país que você escolheu.** Com a região indo e voltando (NA, ROW e NA de novo, por exemplo), a lista de países de uma das trocas podia chegar depois da sua escolha e pôr o primeiro país da lista no lugar — e o "Aplicar" gravava esse. Agora vale a lista da última troca, e nada muda o que você escolheu depois disso. Valia também pra lista que o app pede ao abrir os Filtros e pra uma troca que ficou no meio quando você fechou e abriu os Filtros de novo.
- **Com "Minha área" marcado, o seletor de país fica travado** mesmo quando a lista de países chega depois de você marcar, ou quando a troca de região não carrega.
- **Quem edita só na América do Norte (ou em Israel) e abre os Filtros pelo atalho do ícone não grava mais a região errada.** Quando o app levava você pro seu país com os Filtros abertos e a lista de países ainda chegando, a tela podia ficar com a região "ROW" e os países da América do Norte — e o "Aplicar" gravava os EUA no servidor errado, com uma fila vazia. Agora a tela muda junto: região, país e lista.
- **"Perto de casa" ou "Perto do trabalho" guardado, num perfil que não tem mais esse endereço, não faz mais o app ler a fila inteira a cada busca**: a fila sai por data, como os Filtros mostram, e chega mais rápido.

**Conectar outro aparelho**
- **Quem usa o teclado ou leitor de tela não perde mais o lugar quando o QR vence** com o foco no "Copiar link" ou no "Sem câmera?": o foco vai pro "Fechar", o passo que o aviso de vencido manda dar.
- **Pedindo o código pelo teclado ("Sem câmera? Mostrar um código"), o foco vai pro "Copiar link"** quando o código aparece (e volta pro botão se o pedido falhar). Antes ele se perdia.
- **Com leitor de tela, o "Código expirado" é anunciado quando o QR (ou o código) vence.** Antes ele só aparecia escrito, e quem não enxerga a tela não sabia que precisava pedir outro.

**Modo Desenvolvedor**
- **Ferramentas de leitura do relatório**:
  - com o servidor fora do ar, a triagem não acusa mais "o aparelho roda código diferente do servidor": ela diz que o servidor respondeu com erro e que não havia com o que comparar;
  - quando o limite de tamanho corta o registro do fechar, a triagem diz onde faltam registros (no meio ou no começo) e quantos.

**Textos e manuais**
- **Saíram 11 frases que nenhuma tela do app mostrava**, nas quatro línguas.
- **O manual de instalação diz o que o servidor faz na lixeira de foto**: até 2 gravações no banco do Cloudflare (plano grátis) por exclusão, e mais 1 quando a lista guardada já venceu.

### Ficou pra decisão
- **O "Aplicar" sem sinal**: trocar o filtro, ou só a ordem, sem sinal ainda esvazia a tela e mostra "Você está sem conexão". Há dois caminhos: guardar os filtros e manter a fila com um aviso, como o ↻ já faz, ou, com o "Disponível offline" ligado, abrir os pedidos guardados quando eles forem do filtro escolhido.
- **Avisos com texto novo**: quando a área gerenciada salva some do seu perfil (hoje ela sai do filtro em silêncio), e um "Renovando o acesso…" próprio pro card travado durante a renovação da sessão (hoje ele pede pra esperar a conferência da sessão).
- **A lista de autores vazia no Histórico** não mostra frase nenhuma, e o leitor de tela lê "Foto de X (1 de 1)" num local com uma foto só.

---

## v2026.10.01-01

Sétima rodada da auditoria. Oito auditores revisaram o app de novo depois da v2026.09.29-01, e os consertos cobrem dez áreas: o servidor e a sessão, a conta e as várias abas, a fila e as decisões, os filtros, a foto e o mapa ampliados, o card, o "Disponível offline", a presença e a conversa, o modo dev e os textos.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**Sessão e conta**
- **Quem usa o app um pouco por dia não perde mais a sessão do Waze antes da hora.** O Waze troca o cookie a cada resposta, e o app só guardava a troca se você ficasse mais de uma hora com ele aberto; quem abria por 20 minutos e voltava no dia seguinte seguia com o cookie do login, que é o que vence.
- **Abrir o app gasta menos gravações no servidor**: uma por dia, em vez de três.
- **Quando o Waze responde algo estranho no login, a tela diz "Resposta inesperada do Waze"**, e não que os seus cookies são inválidos. A extensão do Chrome também deixa de dizer que você não está logado no WME nesse caso.
- **Quem entra num aparelho depois de a sessão de outra pessoa cair começa como num aparelho novo**: o Desfazer ligado até a sua própria cota, o "Como funciona" e os avisos de primeira vez — e o "Pular guarda o pedido" desligado: o ↑ não grava estrela no Waze em nome de quem não escolheu isso.
- **A fila de quem entra não vem mais ordenada pela casa ou pela posição de quem estava antes.**
- **O "Sair" avisa quantas decisões ainda esperam envio** — elas são descartadas e não chegam ao Waze.
- **O código de pareamento não é enviado duas vezes** com Enter duplo ou Enter e "Entrar".

**O app aberto em duas abas**
- **"Sair" numa aba encerra as outras também.** Elas voltam à tela de entrada, fecham o que estava aberto e avisam por quê — e nada do que estava nelas vai pro Waze com a sessão de quem saiu.
- **O placar não perde mais o que você fez na outra aba**, e as escolhas nas Preferências ("Pular guarda o pedido", "Ver quem está no app") não voltam atrás quando você age na outra.
- **Cada decisão que esperava a rede sai uma vez só**, e o Histórico conta cada uma uma vez. Antes as duas abas mandavam a mesma decisão e o Histórico contava em dobro.
- **A sessão que cai numa aba não tira mais a que você acabou de renovar na outra.** Antes, a aba renovada caía na tela de entrada ao recarregar.
- **Outra conta entrando numa aba encerra a sessão das outras, com aviso.** Os dados do aparelho são de uma conta só: seguindo, as decisões feitas na aba da conta anterior iam pro placar e pro Histórico da conta nova — ou sumiam da fila de envio sem chegar ao Waze.

**A sua decisão não some nem conta duas vezes**
- **Fechar o app logo depois de rejeitar ou marcar como lido não perde mais a decisão.** Ela fica guardada no aparelho até o Waze confirmar e sai sozinha quando o app abre de novo: o pedido não volta como card nem conta duas vezes no placar. Vale também pro "Rejeitar os N" fechado no meio.
- **Se a sessão cair e voltar sozinha com uma decisão ainda na janela do Desfazer ou a caminho do Waze, o pedido volta como o próximo card**, com o placar e o "Restam" de antes. Com outra conta, a fila começa do zero, como sempre.
- **Pedido que o Waze recusa no "Rejeitar os N" volta como o próximo card**, na ordem, e o card de baixo passa a mostrá-lo.
- **Atualizar com o "Rejeitar os N", o "Marcar todos" ou uma aprovação de foto ainda no ar não termina mais em "Tudo limpo!" com pedidos pendentes**: o que o Waze recusou volta pra fila.
- **"Rejeitar os N" rejeita só os N que o botão mostrou**, mesmo que cheguem mais pedidos do autor com a folha aberta.
- **O resultado do "Rejeitar os N" não abre mais por cima dos Filtros nem da foto ou do mapa ampliados**: com outra tela aberta, ele aparece como aviso e a tela fica como estava.
- **A recusa automática pega também os pedidos do autor que chegam enquanto ela está rodando** (em "Mais antigos" e "Perto de…" o app lê várias páginas seguidas).
- **"Marcar todos"**:
  - fechar o app no meio não traz de volta o que o Waze já marcou;
  - o pedido cuja foto você está aprovando fica de fora (e fora do número do botão);
  - um "Marcar todos" da sessão que caiu não trava mais a sessão que volta, nem a de quem entra depois de "Sair".
  - se a sessão cair no meio e a extensão a renovar, os pedidos que o Waze já tinha marcado saem da fila, em vez de seguirem como card pra serem decididos de novo.

**O card**
- **Se a foto de um pedido de foto não carregar (sem sinal) justo quando você toca ✕ ou ✓, o card volta pra tela** com o aviso "a foto precisa de sinal" e o ↑ ao alcance. Antes ele sumia da tela e o app ficava parado naquele pedido.
- **Com "Pular guarda o pedido" ligado, uma falha passageira não diz mais "Sessão expirada" à toa**: o app confere a sessão e guarda o pedido de novo, como já fazia com o ✕.
- **Pelo teclado, depois de Enter no ✕, ↑ ou ✓, o foco vai pro mesmo botão do próximo card** — e, no "Desfazer", pro botão do card que voltou. Com o dedo ou o mouse nada muda.
- **Tocar na barra "Primeiro os de…" volta a fila à ordem normal**, como a barra promete. O card que está na tela continua nela.
- **Pelo teclado, Enter em "Ver +N" leva o foco pra barra "Primeiro os de…", e Enter na barra o devolve ao "Ver +N"** (ou aos botões do card, quando a série do autor acabou). Antes o foco se perdia nos dois.
- **Pelo teclado, se a foto de um pedido de foto não carregar (sem sinal) com o foco no ✕, o foco passa pro ↑**, o botão que continua valendo, em vez de se perder.
- **Com o card travado esperando algo (o "Marcar todos" terminar, a conferência da sessão, a aprovação de uma foto), tocar no ✕ ↑ ✓, arrastar o card ou usar as setas diz o que se espera.** Um aviso de cada vez, e ele sai assim que a espera acaba. Na janela do Desfazer nada muda: o banner com a contagem já explica.
- **Com a aprovação da foto de um pedido no ar, o card do mesmo pedido fica travado até o Waze responder**: antes, um ✕ ali mandava uma rejeição junto com a aprovação.
- **Num reporte de duplicado, o nome do local duplicado ocupa no máximo duas linhas**, e arrastar o card pra cima volta a pular também em telas estreitas. Quando o nome é muito longo, o fim da frase fica cortado (a distância inclusive); no computador, o nome inteiro aparece ao passar o mouse, e o mapa continua mostrando onde ele está.

**Filtros e "Perto de mim"**
- **O "Aplicar" espera a localização do "📍 Perto de mim".** Tocado enquanto o aparelho ainda buscava a posição, ele gravava "Mais recentes" sem avisar, ou ordenava a fila pelo lugar onde você estava antes.
- **Cancelar depois de um "Perto de mim" que não deu certo mantém a ordem que já valia.**
- **Com a localização permitida mas sem posição** (a localização do aparelho desligada, sem sinal de GPS), o aviso agora diz isso e pede pra conferir e tentar de novo, em vez de mandar liberar uma permissão que já estava liberada.
- **Os Filtros abertos pelo atalho do ícone, ou antes de o seu perfil carregar, não apagam mais a ordem "Perto de casa" (ou "do trabalho") nem a área gerenciada salvas.** A área aparece como "Carregando…" até o perfil chegar.
- **Com a lista de países ainda carregando, o "Aplicar" não apaga mais o estado salvo.**
- **Trocar o idioma nas Preferências traduz na hora a aba Filtros do mesmo modal.**
- **Trocar de país ou de região nos Filtros não leva mais a área gerenciada nem o estado do país anterior** (a busca saía, por exemplo, com uma área de São Paulo na França).
- **Trocar de região com a lista da região anterior ainda chegando não mistura mais os países das duas.**
- **Aplicar outra região logo ao abrir o app não é mais desfeito quando o seu perfil termina de carregar.** Antes, o app podia levar você pra um país de outra região — o Brasil na América do Norte, com a fila vazia.
- **Com os Filtros abertos, quando o app troca o país pro país onde você edita, o seletor mostra o país novo.** Se você já tinha escolhido outro país, vale a sua escolha.
- **Trocar a região nos Filtros e voltar pra que estava valendo devolve o seu país, o estado e a área.**

**Foto e mapa ampliados**
- **No iPhone, o Street View do mapa ampliado abre e o toque duplo aproxima.** No Safari (e em todo navegador do iPhone) os dois não respondiam ao dedo.
- **Se a sessão cair enquanto uma aprovação, exclusão ou correção de nome é enviada, a foto e o nome voltam ao que está no Waze, com o aviso.** Antes, quando a extensão renovava a sessão, ficavam na tela como feitos sem ter chegado ao Waze.
- **Um "sessão expirada" falso em outra chamada não desfaz mais o que você aprovou, excluiu ou renomeou pela foto ampliada**: o app espera a conferência terminar e, com a sessão confirmada, manda de novo.
- **Sem o Desfazer, "Aprovar" e a lixeira ficam travados até o Waze responder.**
- **Aprovar a foto de um pedido depois de desfazer o card anterior tira esse pedido da fila**, e o "Restam" fica certo.
- **Corrigir o nome de novo espera a correção anterior terminar**: o Waze e a tela ficam sempre com o último nome. Enquanto a sessão é conferida, o Enter no campo do nome não salva, e o nome digitado continua lá.
- **Atualizar, aplicar os Filtros ou entrar no treino com o Desfazer de uma foto ou de um nome correndo manda a mudança na hora**, em vez de deixar o card travado sem o botão de desfazer.
- **Aprovar, excluir e renomear vão sempre pro servidor da região em que você estava**, mesmo que você troque de região logo depois.
- **Aprovar uma foto que outro editor já tratou avisa "Já tratado por outro editor 👍"**, como no card.
- **Excluir uma foto com o Waze lento não diz mais "Outro editor já tinha excluído"** sobre a foto que você mesmo excluiu. Se o Waze demorar demais pra responder, o app avisa que não deu e você tenta de novo.
- **No mapa ampliado, a tecla z e o Tab chegam ao "Desfazer".** Na foto ampliada, + e − dão zoom, como no mapa.
- **O leitor de tela descreve a foto ampliada como a do card** (o endereço, quando o local não tem nome).

**Disponível offline**
- **Com o sinal que não anda (o celular diz que tem rede e nada carrega), os pedidos guardados aparecem.** Antes o app esperava a busca desistir e mostrava "Falha ao carregar". O "Tentar novamente" também os traz.
- **Com o servidor do app fora do ar, o app instalado abre com os pedidos guardados**, em vez da página de erro do provedor.
- **A preparação que ficou pela metade continua sozinha quando o sinal volta**, como a linha das Preferências promete. Antes ela só voltava 20 minutos depois.
- **Ligar o "Disponível offline" já sem sinal guarda os pedidos na hora.**
- **Trocar o filtro não traz mais os pedidos guardados do filtro anterior** quando o app reabre sem sinal. Trocar só a ordem mantém o que foi guardado.

**Presença e conversa**
- **Quando a sessão cai e a extensão a renova sozinha, a conversa aberta não fecha mais.** O pedido que você prendeu e o que estava digitado continuam lá, e as mensagens seguem chegando na hora.
- **Com teclado ou leitor de tela, o foco não pula mais pro começo da página** quando chega mensagem com a lista ou a conversa aberta, nem ao pedir "Ver mensagens anteriores".
- **A foto de um pedido que não carrega na conversa não é mais baixada de novo a cada mensagem.**
- **Depois de fechar a conversa, e depois do "Sair", nada dela fica na página.**
- **Mensagem que não sai porque o Waze está fora diz "Não enviada."** O "sem conexão" ficou só pra quando a sua rede falha.
- **O número da pílula não conta mais uma mensagem como duas**, e uma lista atrasada não traz de volta a mensagem que você já leu.
- **Fechar a conversa logo depois de uma mensagem chegar não a deixa mais como não lida.** Pelo ✕, pelo Esc, tocando fora ou pelo voltar do aparelho, o app avisa o Waze que você viu — e ela não volta como "1 mensagem nova".
- **Trocar de país com o Waze fora não deixa mais na tela quem estava no país anterior.**
- **Com o relógio do celular adiantado, a resposta da outra pessoa volta a aparecer na lista de conversas.**
- **A conversa com quem acabou de sair do app segue com o nome da pessoa no topo**, em vez de "Editor".
- **Com o Waze fora, o app não repete mais pedidos a cada ação**: no máximo uma vez por minuto.
- **Fechar o app na janela do Desfazer não manda mais a sua posição pro mapa do WME.**

**Modo Desenvolvedor**
- **Fechar a aba ou recarregar a página com o modo dev ligado não perde mais o registro daquela abertura.**
- **O resumo do diagnóstico não diz mais que o token do tempo real venceu quando ele ainda vale.**
- **Os textos do modo dev chamam cada coisa por um nome só**, e saíram do dicionário dois avisos que o app nunca mostrava.
- **Ferramentas de leitura do relatório**: a tela reconstruída mostra o placar do aparelho; com a porta ocupada, a sugestão de outra porta vem no formato que a ferramenta aceita; a triagem diz quando uma abertura veio do registro do fechar.

**Treino e Desfazer**
- **Fechar o fim do treino pelo Esc, tocando fora dele ou pelo voltar do celular leva à sua fila**, como o "Ir para a fila". Antes o treino ficava preso: o último card de treino na tela, "Restam 0" e os botões sem responder.
- **Com o Desfazer desligado, o fim do treino não promete mais os segundos dele**: avisa que cada ação vai pro Waze na hora.
- **A folha do autor diz o que "Rejeitar os N da fila" faz de verdade**: com o Desfazer ligado, que dá pra voltar atrás nos segundos dele; desligado, que o toque já envia.

**Conectar outro aparelho**
- **Quando o QR vence, a tela para de pedir pra apontar a câmera pra ele, e some o "Sem câmera? Mostrar um código"**, que criava um código novo embaixo do aviso de expirado. O código que você já tinha pedido vale até o fim do prazo dele.

**Tema**
- **Trocar do escuro pro claro pelo botão, com o celular no modo escuro, deixa a barra do sistema e o fundo claros na hora.** Antes eles só acertavam depois de reabrir o app.

**Ajuda e conquistas**
- **A Ajuda diz a verdade sobre a lista de fotos da lixeira**: ela sai do servidor até 1 minuto depois da última vez que você toca na lixeira ou exclui uma foto (dizia "1 minuto depois do toque").
- **A legenda da ⭐ diz o que ela é**: o pedido que você favoritou no WME, a mesma estrela do "Pular guarda o pedido" (dizia que era o local).
- **O ↗ desenhado no "Importante:" da Ajuda fica escuro no tema escuro**, igual ao botão do card.
- **A conquista "Detetive" conta toda rejeição de um pedido de duplicado.** Antes só contava quando o app tinha achado o local original.
- **Em espanhol, a Ajuda chama de "borrar" o apagar foto**, o mesmo verbo do botão da lixeira. **Em francês**, a frase da Privacidade sobre o que o app faz com os seus cookies deixou de ter dois "et" seguidos.

**Manuais**
- **README (instalação numa VM)**: o diretório das sessões é criado já com o dono certo. Com o comando antigo, todo login e todo pareamento davam "Erro interno".
- **README**: a conferência da API com `curl` leva um User-Agent de navegador e explica o 403 do Cloudflare; a tabela dos erros diz o que o app faz hoje com um 401.
- **Extensão**: o manual descreve o protocolo de hoje (a conta que vai junto com o token e a recusa do portão), e a extensão sobe pra 0.3.0 — ela precisa ser publicada de novo pra essas duas coisas valerem.

**Servidor (pra quem hospeda)**
- A chave `ENCRYPTION_KEY` precisa ter pelo menos 32 bytes. Com menos, ou malformada, o servidor da VM não sobe e diz por quê; no Cloudflare, a API responde "Backend não configurado" com o motivo.
- O servidor da VM responde como o Cloudflare: `/index.html` redireciona pra `/`, pedidos grandes demais (mais de 5 MB) são recusados nos dois, e pedidos com dados que não são texto nem número recebem "pedido inválido" em vez de "erro interno".

### Privacidade
- **O LEIA-ME do diagnóstico avisa que, com o Modo Desenvolvedor ligado, o arquivo leva a posição de casa e a do trabalho do seu perfil no WME**, quando o perfil as tem. Ela já ia no arquivo; faltava dizer.

---

## v2026.09.29-01

Sexta rodada da auditoria. Cinco áreas foram revisadas de novo depois da v2026.09.26-01:
- a costura entre os consertos paralelos da rodada anterior (sessão e conta);
- o modo dev e o diagnóstico;
- a foto e o mapa ampliados;
- os textos, a Ajuda e os manuais;
- os filtros e a fila.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**Sessão e conta**
- **Se a sessão cair no meio da triagem, nada do que você decidiu sai com a sessão de outra conta.** O card fica travado até a sessão voltar. O que estava na janela do Desfazer (inclusive excluir ou aprovar foto e renomear o local) é cancelado e volta na tela.
- **Uma decisão que não chegou ao Waze porque a sessão caiu não conta mais no placar.**
- **Entrar com outra conta no mesmo aparelho troca a fila e o cabeçalho na hora**, sem o aviso contraditório "sua fila continua aqui". O que você faz logo depois de entrar não some mais quando o perfil chega.
- **"Sair" enquanto a extensão renova a sessão não é mais desfeito.**
- **A fila de envio não manda mais o mesmo pedido duas vezes** enquanto a sessão é conferida.
- **A fila guardada do "Disponível offline" só reabre para a conta que a guardou.**
- **Depois de trocar de conta, a fila que termina com pedidos pulados não diz mais "Tudo limpo!".**
- **Desligar "Ver quem está no app" sem rede passa a valer**: o desligar vai pro WME quando o perfil chegar.
- **O texto digitado numa conversa não aparece mais na conversa com outra pessoa.**
- **Depois de uma queda de sessão com os Filtros ou o mapa ampliado abertos, o foco do teclado não se perde.**

**Fila e filtros**
- **"Marcar todos" em andamento trava o card**: ✕ ↑ ✓, gesto, teclado e "Rejeitar os N" esperam o lote terminar, e o aviso diz o que se espera. Atualizar no meio não traz de volta o que o lote já marcou.
- **Pedido cuja decisão o Waze recusa volta como o próximo card**, em vez de sumir da fila.
- **"Mais antigos" e "Perto de…" ordenam a fila inteira**, também acima de 500 pedidos. Com fila grande, abrir nessas ordens demora um pouco mais, porque o app lê todas as páginas antes do primeiro card. No total da triagem as leituras são as mesmas.
- **Aprovar a foto do último pedido termina no "Tudo limpo!" com festa.** "Rejeitar os N" que esvazia a fila também mostra o painel de quem terminou.
- **A recusa automática manda cada pedido pro servidor em que ele está**, mesmo se você trocar de região no meio.
- **"Minha área"**: sem o perfil, a fila espera por ele em vez de mostrar o país inteiro. Num perfil sem área de edição, o filtro desliga e o app explica por quê.
- **Filtros**:
  - a categoria salva segue selecionada;
  - o "Aplicar" espera os países da região nova;
  - a lista de estados que não carrega não apaga o estado salvo;
  - trocar de país não pré-seleciona estado de outro país;
  - a dica "só os países que você pode editar" some quando a lista é a inteira.
- **"Perto de mim" pega a posição do momento** a cada escolha.
- **Sair e entrar sem fechar o app mantém os filtros completos.**
- **O "Restam" fica certo** depois de atualizar no meio da recusa automática, do "Marcar todos" ou de uma aprovação.

**Foto e mapa ampliados**
- **A barra de escala do mapa mostrava o dobro da distância.** Agora mede o que diz, e nos zooms mais abertos passa de 50 km.
- **Aprovar, excluir e renomear pelo lightbox não somem mais num falso "sessão expirada".** O app confere a sessão e tenta de novo uma vez; se não der, desfaz na tela e avisa.
- **"Aprovar" e a lixeira só aparecem com a foto carregada.**
- **Aprovar uma foto e atualizar a fila não traz mais o pedido de volta.**
- **Renomeando, tocar fora, arrastar a foto pra baixo, Esc ou ↓ só saem da edição**: o nome digitado não se perde e a foto não fecha. Com 2 ou mais fotos, a foto não passa mais por baixo do campo do nome.
- **O ✨ volta pra foto certa quando uma aprovação é desfeita**, e a pílula do nome fica travada, e parece travada, durante o Desfazer.
- **Mapa ampliado**:
  - ↓ anda pro sul, e o Esc fecha;
  - a roda do mouse e o trackpad dão zoom na medida, e a rolagem lateral não mexe no zoom;
  - o duplo toque aproxima mesmo com o dedo tremendo;
  - o ponto fora de alcance é avisado, como no card;
  - o tile que falha não é pedido de novo sem parar.
- **Fechar a foto ou o mapa devolve o foco ao card**, e o ✨ e a miniatura da proposta têm nome pro leitor de tela.

**Textos e Ajuda**
- **A Ajuda diz que exportar cookies e as extensões recomendadas são "no computador".** Tablets Android não oferecem mais a extensão como forma de entrar.
- **QR de pareamento vencido desativa o "Copiar link"**, e o aviso diz como gerar outro. O contador não mostra mais tempo sobrando quando você volta pra aba. O exemplo do código virou "ABC-234": o código nunca tem o 1.
- **"Sua sessão vence amanhã" quando é amanhã** (antes dizia "hoje"). O aviso conta os dias pelo calendário.
- **O aviso de envio não põe mais a culpa na rede**: nem sempre foi ela.
- **Conquistas**: o Andarilho conta os estados escolhidos no filtro, e o Primeiro resumo vale compartilhar ou baixar.
- **Foco no autor com um pedido só usa o singular**, e sumiu o "pedido(s)".
- **Termos unificados** em espanhol e francês, e "pedidos" no lugar de "PURs" nos 4 idiomas.
- **O texto que aparece antes de o app carregar diz o mesmo que o app carregado.**

**Modo Desenvolvedor**
- **O relatório sai em cerca de 10 s mesmo com a rede pendurada**, e diz o que não chegou.
- **O botão do modo dev não fica mais preso depois de um toque com dois dedos**, e sai de cima dos botões do "Tudo limpo!", da falha de carga e do convite de instalar.
- **Menos alarme falso**: o aviso por cima dos botões não conta mais como toque interceptado, e o tile que falhou acusa uma vez, com a hora. A captura diz qual frase a tela mostrava.
- **Ferramentas de leitura do relatório**:
  - a duração da sessão aparece legível;
  - o offline desligado é dito;
  - a tela reconstruída sai com a fonte, o tema e o cabeçalho do aparelho;
  - o diag-api não chama mais o perfil.

### Privacidade
- **Modo Desenvolvedor: o link do "Conectar outro aparelho" nunca mais vai pro relatório** nem fica guardado no aparelho.
- **Modo Desenvolvedor: desligá-lo, ou sair, numa aba vale pras outras abertas.** O que sobrar é apagado ao abrir o app com o modo dev desligado.
- **A Ajuda é mais exata sobre o que fica onde**:
  - o que o aparelho guarda (o id da conta, o nível e o prazo da sessão);
  - que as fotos e o mapa passam pelo cache do próprio navegador;
  - que ninguém abre os cookies com o que fica guardado no servidor.

  Os prazos citados (21 dias, 5 minutos) são os mesmos do servidor, e um teste confere.

### Mudado
- **O login e o pareamento já dizem de quem é a conta**, e a extensão repassa isso. Vale depois de a extensão ser publicada de novo.
- **As ferramentas de teste sobem o app por um caminho só**, que não mede o servidor de outro processo na mesma porta.
- Quatro frases do CHANGELOG da v2026.09.26-01 foram corrigidas pra dizer o que o código faz.

### Ficou pra decisão
- **Telas do lightbox**: o ✨ por cima do autor e da data na pílula, o aviso do Desfazer por cima das miniaturas e a dica de zoom cortada. Os mockups estão prontos.
- **O aviso "fora deste mapa" no mapa ampliado** fica no meio da tela, como no card, e cobre o marcador do local ao abrir.
- **No card do iPhone SE com diff**, onde o mapa é baixo, a escala encavala no aviso "fora deste mapa".
- **Textos**: dizer na Ajuda que "Ver quem está no app" volta a ligar sozinho depois de 9 dias, e completar a lista do que o app faz no Waze em seu nome.

---

## v2026.09.26-01

Quarta e quinta rodadas da auditoria. A quarta partiu da verificação em produção da v2026.09.25-05 (60 ✓ · 0 ✗). A quinta revisou a fundo seis áreas:
- a entrada e a Ajuda;
- o card e o lightbox;
- o Histórico e as conquistas;
- a fila de envio e o "Disponível offline";
- a presença e a conversa;
- o servidor.

Cada conserto tem um teste que reprova quando ele é desfeito.

### Corrigido

**Entrada, sessão e Ajuda**
- **Outra conta entrando no mesmo aparelho não herda mais os dados da anterior.** Isso acontecia depois de uma queda de sessão, que não passa pelo "Sair". Quem entrava com outra conta ficava com:
  - o placar, o Histórico e as conquistas de quem estava;
  - a lista de autores, o autor em foco e a foto do perfil;
  - a recusa automática e as conversas.

  As ações que esperavam rede, inclusive as feitas antes de o perfil carregar, iam pro Waze no nome de quem entrou. Agora cada ação guardada leva a conta de quem a fez. Quando o app reconhece outra conta, os dados da anterior saem do aparelho, com um aviso.
- **A extensão de Chrome só é oferecida onde instala**: Chrome, Edge e afins, no computador. No Firefox, no Safari e no iPad (que se apresenta como Mac) ela era um caminho sem saída. No celular, a Ajuda não a chama mais de "mais fácil" e ganhou o passo do código e do QR.
- **Quem a entrada não aceita (nível ou área) e usa a extensão agora vê o motivo.** Aparece o mesmo "Acesso restrito" do login por arquivo, e a extensão não tenta mais 4 vezes seguidas. Isso precisa da extensão atualizada.
- **Depois de "Sair" e entrar de novo sem fechar o app**, a extensão volta a reconectar sozinha quando a sessão cai.
- **Abrir um QR ou link de pareamento vencido num aparelho já conectado não desconecta mais.** Aparece o aviso de sempre e o app segue na sua fila.
- **O atalho do ícone aberto sem sessão não dispara mais sozinho depois do login.**
- **Quando a sessão cai, o que estava aberto fecha**: os Filtros, a foto e o mapa ampliados e a conversa. O voltar do aparelho continua funcionando, e o que estava digitado na conversa não some sem ser enviado.
- **Com rede lenta, a tela de entrada do celular não mostra mais a extensão como "recomendada"** nem o requisito antigo ("nível 3+"). No Firefox e no Safari do computador, a lista de entrada não começa mais por um "OU LOGIN MANUAL" solto.
- **Sem sessão, a Ajuda não oferece mais "Ver de novo Como funciona".**
- **O código de pareamento colado entra inteiro**, mesmo com espaço, quebra de linha, outro traço ou o rótulo "Código:" junto. O link mostrado pra copiar à mão não some mais enquanto você o seleciona.
- **iPhone com o app na tela de início**: a entrada e a Ajuda mandam pro código digitado. Apontar a câmera pro QR abre o Safari, fora do app.
- **Os avisos de sessão dizem só o que o app sabe.** Sem resposta do servidor, o aviso é "não deu pra confirmar a sessão agora", e a sessão que caiu não é mais chamada de "vencida por inatividade".
- **Se o Waze estiver fora do ar na hora de entrar**, a mensagem aparece no seu idioma. Antes vinha em português.
- **Quem entra colando os cookies no formato de cabeçalho** (copiado do DevTools) não é mais desconectado em poucos dias.
- **"Minha área" funciona pra quem tem área de edição em várias partes ou com muitos detalhes.** Antes o filtro vinha vazio ou o perfil não carregava.
- **Um nome por coisa**: "nível" em todo o "Acesso restrito", e "Instalar o aplicativo" nos dois lugares onde se instala o app.
- **O "Entendi" do "Acesso restrito" tem cara de botão no tema escuro.**

**Card, gestos e lightbox**
- **Dar pinça na foto do card não decide mais o pedido.** Abrir ou fechar os dedos marcava como lido ou rejeitava. Agora o segundo dedo cancela o arraste e o card volta pro lugar.
- **Puxar o card pra baixo não rejeita nem marca como lido**, mesmo com a mão desviando pro lado. O selo do lado só acende quando soltar ali decide.
- **No computador, arrastar o card pela foto ou pelo mapa funciona.** Antes o card grudava no cursor, e o clique seguinte (em Filtros, por exemplo) pulava o pedido. Soltar o arraste também não abre mais a foto nem o mapa ampliado.
- **Aprovar uma foto e seguir em frente não decide mais o pedido seguinte.** Se a aprovação chegava enquanto o card saía, o ✓, a seta ou o arraste caíam no pedido que entrava. O mesmo vale pro fim do "Marcar todos".
- **Teclado**:
  - com a lista de "Mudanças propostas" ou o texto do reporte em foco, as setas rolam o texto;
  - a tecla z também desfaz a exclusão e a aprovação de uma foto e o nome novo do local;
  - o Tab chega ao botão Desfazer por cima da foto.
- **Desfazer a exclusão de uma foto com o lightbox reaberto** devolve o ✨ à foto certa, e ela volta a poder ser aprovada.
- **Mini-mapa**: um ponto muito longe não tira mais do mapa os que cabem, e o aviso diz qual ficou fora e a que distância. Girar o celular refaz o mapa no tamanho novo.
- **Mapa ampliado**: um pedido que move o local dezenas de km abre mostrando os dois pontos.
- **Renomear com nome longo**: a pílula com o nome antigo não passa mais da borda da tela.
- **"Nível de trava" nas mudanças aparece como no WME** (de 1 a 6).
- **Excluir fotos em sequência no mesmo local não apaga mais a foto que outro editor acabou de subir.** E depois de aprovar uma foto dá pra excluí-la (ou excluir outra) na hora, sem erro.
- **Pedido "Duplicado"**: quando o Waze demora pra dar o nome do local, a fila não espera mais por isso. O card aparece como "Duplicado", sem o nome.

**Fila de envio e "Disponível offline"**
- **Fechar o app com sinal ruim durante o "Desfazer" não perde mais a decisão**: ela fica guardada e sai quando a rede voltar.
- **Uma decisão que o Waze recusa sempre não fica mais repetindo com avisos a cada segundo.** Com a sessão confirmada ativa, o app desiste dela e avisa uma vez.
- **Um pedido que o Waze recusa com erro de servidor não segura mais os outros na fila de envio.**
- **A recusa automática da conta anterior não age mais no nome da nova.**
- **Uma falha passageira de sessão ao buscar mais pedidos não interrompe mais a reposição da fila.**
- **"Disponível offline"**:
  - trocar de região ou de país não faz mais a fila antiga reaparecer ao reabrir sem rede;
  - o mapa guardado é atualizado a cada preparação, e não falha mais logo depois de o app acordar;
  - a preparação não fica mais "preparando" pra sempre com a conexão pendurada.

**Presença e conversa**
- **A conversa aberta e lida não volta a contar na pílula.** A lista que chegava logo depois de abrir a conversa (ou na volta do segundo plano) devolvia "1 mensagem nova" com a mensagem já na tela, e o "lida" que dava certo não zerava o número.
- **A conversa só é dada como lida quando o Waze confirma.** Se o "lida" falhou ao abrir, o app tenta de novo com a conversa aberta.
- **O chat em tempo real não fica mais parado por um problema no token.** Quando o Waze não entregava o token, a renovação falhava ou o Google o recusava, as mensagens paravam de chegar ao vivo até reabrir o app. Agora o token que ainda vale segue em uso, e o app pede outro na próxima resposta do servidor, no máximo a cada 5 minutos.
- **O pedido preso numa conversa não vai mais parar na conversa com outra pessoa**, nem aparece pra outra conta depois do "Sair".
- **Se a conversa não carregou, o aviso e o "Tentar de novo" não somem** quando chega ou sai uma mensagem. "Ver mensagens anteriores" mostra que está carregando e, se falhar, diz que não deu e oferece "Tentar de novo".
- **Trocar de país com uma ação no ar não mistura mais as listas** de quem está no app. A lista também não aparece mais pela metade quando a conexão com o Waze cai no meio.
- **Leitor de tela**:
  - a mensagem com pedido é anunciada pela pergunta e pelo pedido, não mais pelo link do WME soletrado;
  - as linhas da lista separam nome, nível, distância e "N mensagens novas";
  - o cartão do pedido na conversa lê a pergunta e o recibo.

**Histórico, conquistas e Resumo do mês**
- **A aba Histórico mostra na hora** o pedido que acabou de ser confirmado e o idioma trocado nas Preferências.
- **Com o app aberto em duas abas, uma não apaga mais o trabalho da outra.**
- **Tocar numa conquista, na escada, num interruptor ou numa lixeira não joga mais o foco pro começo da página.** Ao fechar o Resumo do mês, o foco volta pro botão de Filtros.
- **Esquecer um autor pela lista tira na hora o "✕ N" do card.**
- **Autores**: "rejeitado hoje / há N dias" segue o seu dia (no Brasil, virava às 21h). A folha do autor não afirma mais "nos últimos 30 dias".
- **Recusa automática**: com dois autores na mesma leva, o aviso não põe tudo na conta de um só.
- **Conquistas**:
  - trocar de idioma não conta mais pra "Poliglota";
  - "Tudo limpo" só vale com a fila limpa de verdade e confirmada, e o Desfazer não a deixa mais pra trás;
  - o Desfazer do lightbox conta pra "Segunda chance";
  - a primeira conquista do aparelho, quando é de evento, é anunciada;
  - o trabalho feito sem rede conta pela hora e pelo dia em que foi feito.
- **Resumo do mês**:
  - "1 rejeitado", "1 lido" e "1 pedido do mapa" no singular;
  - o dia mais forte vem com o mês;
  - sem perfil carregado, a imagem não inventa nome nem nível;
  - a imagem tem uma descrição com os números.
- **Renomear**: a resposta que chega depois do "Sair" não grava mais nada.

**Idioma e acessibilidade**
- **Trocar de idioma traduz na hora** o aviso do Desfazer nas Preferências, a linha do "Disponível offline", o nome da pílula de quem está no app e o do botão de Filtros. Antes, o aviso do Desfazer e o nome da pílula ficavam em português até o app ser aberto de novo.
- **Leitor de tela no Histórico**: a conquista diz se está ganha ou trancada, o degrau atual é anunciado, e os controles dizem o nome do autor.
- **Teclado**: fechar uma janela aberta pela Ajuda, ou sair dela pelo teclado, deixa o foco num botão na tela, e não no topo da página. "Conectar outro aparelho" abre com o foco em "Fechar".
- **Comando de voz**: o botão "By AG" tem "By AG" no nome.
- **Francês**: "nouvelle" no selo, e frase natural na folha do autor.

### Privacidade
- **Entrar pela extensão fecha a janela "Colar"** e apaga o cookies.txt que estava no campo.
- **"Sair" apaga do aparelho o cabeçalho do perfil** e a lista de recursos carregados que o diagnóstico leva, com a foto de perfil e as fotos dos pedidos.
- **A Ajuda diz o que fica no servidor além dos cookies**: ao tocar na lixeira de uma foto, a lista de fotos daquele local fica guardada por até 1 minuto. Isso vale também na VM, onde a lista ficava até a limpeza de hora em hora.
- **Modo Desenvolvedor**: "Sair" e desligar o modo dev apagam o diagnóstico guardado mesmo com o armazenamento do navegador travado.

### Mudado
- **Na VM, o navegador volta a receber "não mudou" (304) com o Cloudflare na frente.** A borda troca o ETag por um "fraco", a VM só aceitava o original, e por isso cada abertura baixava o app inteiro de novo.
- **A VM responde igual ao Cloudflare**:
  - a API pelo mesmo caminho (`/api/./sessao` é a rota `sessao` nos dois);
  - endereço desconhecido dá "não encontrado", e não a página do app;
  - os mesmos tipos de arquivo e o mesmo cache.
- **Na VM, porta ocupada derruba o processo com código de erro.** Saía com 0, que um supervisor lê como sucesso.
- **Sem mudança na tela**: correções de segurança e de cota no servidor. Toda rota que escreve confere o id, e uma resposta truncada do Waze não é lida pela metade.
- **A extensão de Chrome ganhou o aviso de "acesso restrito"** e precisa ser publicada de novo pra ele valer. Até lá, o app novo com a extensão antiga se comporta como antes.
- Comentários do código com o portão de entrada certo (L2+AM) e o adaptador do Cloudflare de hoje. `docs/auditoria-2026-09.md` guarda o estado da auditoria, pra ela continuar depois de uma parada.

### Ficou pra decisão
- **Contraste de dois botões**: "Instalar o aplicativo", no "Tudo limpo!", e "Tentar novamente", na falha de carga, têm texto branco sobre ciano a 3,68:1, abaixo dos 4,5:1 do WCAG. Os botões equivalentes do app medem 5,36:1. Trocar a cor muda a tela, e mudança de tela passa por mockup antes.

---

## v2026.09.25-05

Terceira rodada da auditoria, com a verificação em produção da v2026.09.25-04 (58 ✓ · 0 ✗).

### Corrigido
- **A fila que termina com pedidos pulados não diz mais "Tudo limpo!".** Ela diz "Fim da fila" e que os pulados continuam pendentes, e o "Verificar novamente" logo abaixo traz todos de volta. Antes, quem pulava tudo lia "Tudo limpo!" e "confira o país e a região".
- **Aprovar e excluir foto tentam de novo numa oscilação de rede**, como o renomear já fazia (antes a primeira falha já virava "não deu").
- **Renomear um local ou excluir uma foto vale também pros outros pedidos do mesmo local na fila**: o card seguinte do mesmo local mostrava o nome antigo e a foto que já tinha saído.
- **O card de baixo da pilha acompanha a fila**: quando uma página nova chega ou a recusa automática tira pedidos, ele mostra o pedido que vem de fato, e o "Ver +N" do card da frente é recontado. A distância de uma entrada proposta no card de baixo passa a ser medida até o local DELE (era até o do card da frente).
- **"Ver +N" (a série de um autor) não se desfaz quando chega uma página nova**: a série dele continua na frente até acabar.
- **Street View no mapa ampliado**: dar zoom no + e no − não troca mais o ponto do pedido pelo meio do enquadramento.
- **Desligar o "Ver quem está no app" sem sinal** agora vale também no WME assim que a rede voltar; antes você continuava visível lá.
- **Conversa**: a mensagem que o Waze recebeu não vira mais "Não enviada" quando a resposta se perde no caminho; a foto do pedido recebido que não carrega sai da folha, em vez do ícone de imagem quebrada; trocar de país com a lista carregando não deixa mais o tempo real parado nem o país novo sem lista; e com a hora do celular errada, a mensagem nova não conta mais duas vezes nem some.
- **Quem usa leitor de tela ouve a mensagem que chega com a conversa aberta.**
- **"Sair" cancela os códigos de pareamento que o aparelho mostrou**: antes o QR seguia valendo 5 minutos depois de sair.
- **"Disponível offline"**: a preparação não fica mais presa se o armazenamento do aparelho encher ou não responder, e o mapa guardado não some por duas leituras da lista terminando fora de ordem.

### Segurança
- **O `cookies.txt` colado sai do campo por qualquer caminho de fechar a janela** (Esc, tocar fora, voltar). Antes só o "Cancelar" o apagava, e num aparelho compartilhado a próxima pessoa podia reabrir a janela e ler o arquivo inteiro.
- **A foto de um pedido recebido na conversa só é aceita do servidor de fotos do Waze** (antes, de qualquer endereço `*.waze.com`).
- **O servidor recusa lote de "marcar como lido" acima de 500 pedidos e ids que não sejam texto ou número.**

### Mudado
- **Na VM, a sessão é gravada de forma atômica** (um processo derrubado no meio da gravação não corrompe mais a sessão de ninguém).
- **Modo Desenvolvedor**: o diagnóstico não acusa mais "código diferente do servidor" em todo relatório de produção (era o script que o Cloudflare injeta a cada resposta); os filtros de cada captura são os daquele instante; a coordenada de uma entrada proposta não sai mais cortada; o aviso de ResizeObserver não vira "erro de JS" nem captura; os botões travados de propósito na janela do Desfazer não viram alerta; o código de pareamento não entra no relatório; e o registro do tempo real mostra o erro da conexão atual.
- **README**: o ícone de filtros é o funil, o app abre no país do seu perfil, e o ↑ com "Pular guarda o pedido" dá a estrela.

### Ficou pra decisão
- **O português aparece antes da tradução** pra quem usa o app em inglês, espanhol ou francês: medido, 2,75 s na primeira visita num 3G rápido (a partir da segunda, ~60 ms). Esconder o texto até traduzir muda a tela de abertura, e mudança de tela passa por mockup antes.

## v2026.09.25-04

Segunda rodada da auditoria, com a verificação em produção da v2026.09.25-03.

### Corrigido
- **A rede voltando traz de volta os pedidos pulados sem sinal.** Na v2026.09.25-03, quem pulava tudo sem rede (por exemplo os cards de foto cuja foto não veio) via a fila terminar vazia quando a rede voltava, com os pedidos ainda pendentes. Achado pela auditoria em produção: com a fila vazia, a volta da rede e o "Tentar novamente" voltam a atualizar a fila.
- **Sem sessão, quem usa o app em espanhol volta pra tela de entrar.** O aviso "Sesión expirada" não era reconhecido, e a tela ficava em "Falha ao carregar".
- **Horário de verão no Histórico**: a maior sequência de dias contava um dia a mais atravessando a troca de horário (Europa, Reino Unido, México), e as contagens da semana e do mês erravam perto da meia-noite.
- **Zoom da foto ampliada**: o ponto sob os dedos fica parado. Depois do primeiro zoom a foto escorregava a cada movimento da pinça.
- **Excluir duas fotos do mesmo local em seguida** não manda mais a primeira de volta: a lista guardada por alguns segundos pra acelerar a exclusão era a de antes dela.
- **O botão direito do mouse não arrasta mais o card** (soltar além do limite rejeitava ou marcava como lido sem querer).
- **Tab na foto e no mapa ampliados** não sai mais pro card de trás.
- **A sessão caindo com uma ação na janela do Desfazer** não deixa mais um pedido a mais no placar.
- **"Restam" mostra "—" sem rede com a fila vazia**, em vez do número antigo.
- **A conversa volta a receber mensagens assim que a rede volta**: aberto sem sinal, o app ficava até 5 minutos sem o tempo real.
- **"Disponível offline"**: o mapa guardado fica só com o que a fila usa. Antes ele crescia a cada fila nova, sem limite.
- **Textos**: o "Sair" e a Privacidade dizem exatamente o que fica no aparelho (o idioma e o tema ficam; as conquistas e a lista de autores rejeitados saem); em espanhol, o placar e os avisos concordam com "solicitud" (Leídas, Rechazadas, Saltadas); em francês, "marquée comme lue"; apóstrofos tipográficos em inglês e francês; frases em inglês revistas.
- **Modo Desenvolvedor**: o diagnóstico passa a comparar de verdade o código do aparelho com o do servidor (a comparação passava pelo service worker e dava "igual" sempre), e cada leitura dele tem teto de tempo; as sentinelas não acusam mais "mapa fora da caixa" nem "alvo pequeno" no meio do arraste; e o botão flutuante não fica mais preso ao ser segurado sem arrastar, não se move com outro dedo na tela, responde a Enter/Espaço e volta dentro da tela ao girar o aparelho.

### Mudado
- **Uma leitura do armazenamento de sessão por ação, não duas**, no plano grátis do Cloudflare.

### Segurança
- **As respostas da API saem com `nosniff`** nos dois destinos (Cloudflare e VM), e os erros da VM com o conjunto de cabeçalhos de segurança.

## v2026.09.25-03

Primeira rodada da auditoria completa do app, feita antes do anúncio pros Global Champs.

### Corrigido
- **A região NA (Estados Unidos e Canadá) voltou a funcionar.** O app mandava todo pedido da América do Norte pra um servidor do Waze que não existe, e nada abria: nem a fila, nem o perfil, nem a lista de países. A opção "World", que era esse mesmo servidor com outro nome, saiu do seletor, e quem a tinha escolhido passa pra NA sozinho.
- **Você já entra no país onde edita.** O app abria sempre no Brasil, e quem edita em outro país via "Tudo limpo!" sem ter tratado nada. Agora ele vai pro país que o seu perfil no WME diz que você edita, trocando até de região se for o caso, e avisa. Dá pra mudar em Filtros como sempre.
- **O "Tudo limpo!" só comemora o que você tratou.** Abrir o app numa fila vazia soltava confete e liberava a conquista "Tudo limpo". E a frase "Você processou todos os pedidos" aparecia pra quem não tinha processado nenhum: nesse caso ela agora sugere conferir o país e a região.
- **Aprovar foto não sai mais no pedido errado.** Se a aprovação de uma foto falhasse depois que você já tinha aberto outro pedido, a marca ✨ e o botão de aprovar iam parar na foto desse outro pedido. Agora o botão só aparece num pedido de foto nova, na foto dele.
- **Aprovar ou excluir sem o Desfazer não mostram mais sucesso quando o Waze recusa.** A foto pendente chegava a aparecer como aprovada (e ganhava a lixeira) com a aprovação recusada. E o servidor não exclui mais foto que ainda é proposta de um pedido.
- **Aprovar e fechar a foto em menos de 3 segundos avança o card**, como aprovar com calma. Antes o pedido aprovado ficava na frente, e o ✓ seguinte o contava de novo.
- **O modo treino não mistura mais com a fila de verdade.** Entrar no treino enquanto a fila carregava podia congelar a aba ao sair dele, e deslogado ele ligava escondido. O placar do treino também não mexe mais no seu placar.
- **"Sair" e entrar de novo sem fechar o app** funciona de verdade: antes o histórico, as conquistas e a reincidência paravam de contar até recarregar. E a resposta de uma ação que ainda estava no ar na hora do "Sair" não grava mais nada no aparelho, nem a conversa.
- **Ir pra outro app durante o Desfazer não deixa mais o card travado.** O botão "Desfazer" some junto com a ação que já saiu, e o rejeitar em lote que não chegou a sair volta pra fila.
- **Uma ação que dava "sessão expirada" por engano não se perde mais**: ela vai pra fila de envio e sai assim que a sessão se confirma.
- **Trocar de região com ações ainda saindo** não as manda mais pro servidor errado.
- **O "Disponível offline" prepara tudo ao abrir o app**, sem esperar a primeira ação, e não diz mais "Pronto" antes de preparar. Uma foto que o Waze tirou do ar não trava mais a preparação.
- **Praticar com o "Disponível offline" ligado não troca mais a fila guardada pelos exemplos do treino**: antes, os exemplos podiam voltar como pedidos de verdade na próxima abertura sem rede.
- **Sem rede, o app abre mesmo depois de uma atualização baixada pela metade**, e o atalho "Filtros" do ícone também abre sem rede.
- **O `cookies.txt` do curl e das extensões do Firefox** (com as linhas `#HttpOnly_`) entra; antes o login dizia "cookies expirados".
- **Só as linhas do Waze saem do seu aparelho** quando você entra pelo `cookies.txt`. Antes o arquivo inteiro (que traz os cookies de todos os sites do navegador) ia até o servidor, que só então separava os do Waze.
- **Renomear um local pra um nome com "Duplicate" ou "Already"** não volta mais como "já tratado".
- **"Marcar todos como lidos" marca só o que o aviso contou**, e não para mais no primeiro pedido que outro editor já resolveu: o Waze processava o lote até ele e deixava o resto sem ler, e o app mostrava erro sem ter feito nada. Agora vai em partes, a parte com problema vai um a um, e o Histórico conta o lote como conta o ✓.
- **A recusa automática não pega mais o card que está na tela.** O interruptor diz "os próximos": o card aberto, de onde a pessoa o ligou, fica pra ela decidir.
- **O sinal caindo no meio de uma busca não desiste mais da fila** quando há cards pra seguir, e a volta da rede não traz de volta o que você pulou.
- **Card de foto sem a foto (sem sinal)**: nem o gesto nem as setas decidem mais; antes só os botões travavam.
- **Fechar o app na janela do Desfazer e reabrir sem sinal** não traz mais de volta, como card, o pedido que acabou de sair.
- **Conversa**: a mensagem que chega enquanto a conversa está abrindo não some mais; o "Lida" que não chegou ao Waze (sem sinal) é mandado de novo; e o tempo real não fica mais tentando reconectar a cada segundo quando a conexão cai logo depois de abrir.
- **Filtros: trocar a região traz os países dela** (antes o seletor seguia com os da região anterior, e aplicar gravava uma combinação sem pedidos), e "Aplicar" com a lista ainda carregando não apaga mais o país nem o estado escolhidos.
- **O perfil que não carregou na abertura (sinal ruim) é pedido de novo** na próxima resposta que chegar; antes os recursos de L6, a recusa automática e a lista de quem está no app só voltavam recarregando.
- **Depois de "Sair", trocar de aba e voltar não entra de novo sozinho** pela extensão.
- **Com a letra do sistema bem grande, o texto do card volta a rolar** quando não cabe. Arrastar em cima dele pulava o card em vez de rolar o texto; agora o arraste do card começa pela foto, como já era nas listas de mudanças e no comentário do reporte.
- **O tipo "Atualização" aparece traduzido**, no card e no pedido que um colega manda pela conversa. Ele saía em inglês em todos os idiomas, e na folha do pedido recebido aparecia o código interno.
- **"Falta 1", não "Faltam 1"**: a contagem do Modo Desenvolvedor, a da patente e a do Desfazer usam o singular quando falta um só.
- **O card "A foto precisa de sinal" se recupera sozinho quando a rede volta**, como o aviso promete: a foto aparece e o ✕ e o ✓ destravam. Antes ele ficava travado até você pular.
- **O resultado do "Rejeitar os N da fila" diz o que aconteceu de verdade**: com um pedido só, "1 rejeitado"; sem rede, os que ficaram esperando envio aparecem assim (antes diziam "Foram pro Waze"); e o título não afirma mais "resolvidos" quando algum falhou.
- **Textos**: em francês o ↑ tem um nome só, "Passer" (era "Ignorer" no botão e no placar e "Passer" no treino); em espanhol e francês a recusa automática dizia "só as próximas" em vez de "automaticamente"; o Desfazer diz "Pedido rejeitado" (dizia "Place") nos 4 idiomas; o resumo do mês em francês não diz mais "bilan de octobre"; e, no treino, o ↑ explica a estrela quando o "Pular guarda o pedido" está ligado (dizia que pular não envia nada).
- **O título da página e a descrição do link** (o que aparece ao compartilhar no Discord ou no WhatsApp) estão em inglês neutro, e o crédito da extensão na tela de entrada é traduzido.
- **A Ajuda e a Privacidade dizem exatamente o que o app grava no Waze**: além de rejeitar, marcar como lido e dar estrela, enviar as mensagens da conversa; e, pra L6+AM ou staff, aprovar a foto nova, excluir foto do local e corrigir o nome.

### Segurança
- **O portão de acesso (nível 2+ com área, ou staff) não tinha mais atalhos.** Dava pra criar sessão e agir mandando cookies direto pro servidor, sem passar pela conferência de nível. Agora a única porta é o login normal, e o perfil reconfere o portão a cada abertura: quem perdeu o nível ou a área no Waze perde a sessão.

### Mudado
- **Modo Desenvolvedor: desligar com registros ainda não baixados pede um segundo toque.** O primeiro avisa quantos se perderiam; o segundo, nos 15 segundos seguintes, desliga e apaga.
- **Na Ajuda, "Praticar", "Conectar outro aparelho" e "Sair" só aparecem depois de entrar.**

## v2026.09.25-02

### Corrigido
- **O "Tudo limpo!" não aparece mais com pedidos pendentes.** Numa fila com mais de 500 pedidos, o Waze entrega a fila em páginas, e cada página é contada sobre a lista daquele momento. Quando a pessoa terminava a primeira página, os pedidos da segunda já tinham subido pra primeira: a segunda vinha vazia, e o app mostrava "Tudo limpo!" com dezenas de pedidos pendentes, que só apareciam ao atualizar. Agora o app sempre busca de novo a partir do começo da lista e deixa de fora o que a pessoa já viu. Os pedidos que chegam durante a triagem também passam a entrar.
- **Sem sinal no meio da triagem, o app espera em vez de desistir.** Antes, a busca falhava com um aviso de erro e a fila não era mais completada. Agora, enquanto houver cards, ele segue sem avisar nada e busca de novo na próxima ação com sinal. Se a fila acabar sem sinal, a tela é "Você está sem conexão", e os pedidos voltam sozinhos quando a rede voltar.
- **Com o "Disponível offline" marcado**, a fila guardada aberta sem rede termina em "Você está sem conexão" em vez de "Tudo limpo!", e o app volta a buscar sozinho quando a rede voltar. Os pedidos que entram numa nova busca já são preparados na hora (foto e mapa), sem esperar o próximo ciclo de 20 minutos.

## v2026.09.25-01

### Corrigido
- **A fila não repete mais um pedido quando carrega a próxima página.** A fila grande vem do Waze em mais de uma página, e o local que fica na divisa entre duas páginas vinha nas duas com os mesmos pedidos. Esses pedidos apareciam de novo mais adiante na fila, e o "Restam" os contava duas vezes. Medido na fila do Brasil: 5 repetidos em 697.

## v2026.09.24-03

### Removido
- **A sala antiga de presença saiu do servidor.** Desde a v2026.09.24-01 a lista de quem está no app e a conversa são as do WME, e as peças antigas ficaram no servidor sem ninguém chamando: a sala por WebSocket, o crachá, o TURN e a rota que os entregava. Agora saíram. **Nada muda pra quem usa o app.**

### Notas
- Pra quem mantém uma instalação: o deploy apaga o Durable Object da sala sozinho (a migração está no `wrangler.jsonc`). Os Secrets `TURN_KEY_ID` e `TURN_API_TOKEN` e o app TURN do Realtime podem ser apagados; numa VM, também as variáveis `TURN_URLS`/`TURN_SECRET`, o coturn e as linhas de WebSocket do proxy.

## v2026.09.24-02

### Corrigido
- **Ajuda → Quem está no app: com a mesma letra das outras seções.** O texto dela saía maior que o do resto da Ajuda e o título vinha sem os dois-pontos que os outros têm. Agora ela segue o mesmo padrão, nos 4 idiomas.
- **Em português, "app" agora é masculino, como se fala no Brasil**: "no app", "do app", "Quem está no app", "Ver quem está no app". E onde a tela dizia "aplicação", agora diz "app".
- **A página do projeto (o README) voltou a dizer o que o app faz.** A conversa passa pelo chat do Waze e fica guardada lá (a página dizia que ia direto de um aparelho pro outro), o Desfazer dura 3 segundos (dizia 5) e o acesso é pra nível 2+ com Area Manager (dizia 3+).

### Mudado
- **A seção "Quem está no app" subiu pra logo depois de "Como usar"**. Antes ela era a última da Ajuda, depois das extensões de login, longe de quem procura saber o que é a pílula 👥.
- **O "Ver quem está no app" só muda quando você mexe nele.** Ficar invisível pelo WME não desliga mais a opção no app: por padrão você aparece pra quem usa o app enquanto tria.
- **Modo Desenvolvedor: o diagnóstico ficou pronto pros relatos da lista e da conversa.**
  - Ele conta a história da lista e do chat: quando a lista mudou ou falhou, quando o tempo real conectou, caiu e voltou, cada conversa aberta e cada envio.
  - Diz **por que** a lista está como está: quantos estão no WME agora, quantos com o app, quantos no país do seu filtro, e quantas conversas o Waze tem contra quantas entram no app.
  - Com o modo dev ligado, leva também as conversas que passaram pelo app. O LEIA-ME de dentro do arquivo avisa isso.
  - Ficou menor: o código do app entra só como tamanho e versão, o que já basta pra saber se o aparelho roda uma versão velha.

## v2026.09.24-01

### Mudado
- **A pílula 👥 e a conversa passaram a usar a presença e o chat do próprio Waze.**
  - A pílula mostra quem está usando a **app** no mesmo país do seu filtro, nos últimos 15 minutos. Antes era quem estava conectado na mesma fila naquele instante.
  - A lista tem duas partes: **Triando agora**, com a distância até onde cada um está triando ("a 3 km daqui"), e **Conversas**, com as mais recentes e toda conversa com mensagem nova.
  - A conversa **fica guardada** no chat do Waze e aparece também no chat do WME de vocês dois — o topo da conversa avisa isso. Dá pra escrever pra quem já saiu do app: a pessoa lê quando voltar. Por isso acabou o "Não chegou".
  - Recibos: ✓ **Enviada** e ✓✓ com a palavra **Lida**. Se o envio falhar, a mensagem diz "Não enviada, sem conexão" com um **Tentar de novo** ao lado.
  - A conversa mostra a separação por dia ("Ontem", "Hoje") e, no topo, se a pessoa está no app agora (com o nível e a distância) ou fora dele.
  - O pedido mandado pela conversa continua chegando como cartão pra quem usa o app. Pra quem lê pelo WME, ele chega como texto com o nome do local e um link que abre o pedido no editor.
  - Com mensagem nova, a pílula aparece com o balão mesmo sem ninguém no app.
  - Mensagem de quem só usa o WME não aparece no app: ela fica no chat do WME.
- **"Ver quem está na fila" virou "Ver quem está na app"**, e o título da lista, "Na app agora".
- **Ajuda → Quem está na app**: diz como a lista e a conversa funcionam agora, e que o WME mostra no mapa quem está triando, até uns 15 minutos depois da última ação.

### Notas
- Nada disso consulta o servidor do app periodicamente. A lista chega junto das suas decisões (✕ e ✓), e ao abrir o app, a lista ou a conversa. Mensagem chegando vai do Waze direto pro seu aparelho, sem passar pelo servidor do app.
- **Sair** apaga do aparelho o que a conversa guardava nele (quais conversas são do app e até onde cada pessoa leu).

## v2026.09.23-03

### Corrigido
- **Ajuda → Privacidade: a lista do que o app faz com os seus cookies ficou completa.** Ela dizia "rejeita, marca como lido e aprova ou exclui foto nova. Nada além disso", mas o app também põe ⭐ no pedido (com o "Pular guarda o pedido" ligado) e corrige o nome do local. Agora a lista traz as duas coisas, nos 4 idiomas, e não promete mais que é só isso.

### Notas
- Primeira parte da troca da presença pela infraestrutura do próprio Waze: quem usa o app passa a aparecer no mapa do WME enquanto tria, de carona nas decisões que o app já manda, sem nenhuma requisição a mais. Nada muda na tela do app.

## v2026.09.23-02

### Corrigido
- **Conversa: quando o colega sai, ela diz que ele saiu, e não muda de ideia depois.** Às vezes o aviso de que a conexão fechou chegava antes do aviso de que a pessoa tinha saído da fila. Nesses casos, a mensagem que estava a caminho mostrava "Não chegou — a conexão caiu". Uns 15 segundos depois, o topo da conversa trocava "fulano saiu da fila" por "Não deu pra conectar com esta pessoa", sobre alguém com quem você estava conversando. Agora vale o aviso da fila: a mensagem diz que não chegou porque a pessoa saiu, e o topo não muda mais.

## v2026.09.23-01

### Corrigido
- **"Perto de mim" no iPhone: a mensagem de localização negada agora diz o que fazer.** Quem negava a localização e depois a liberava nas configurações via a mensagem pedir pra "tentar de novo" — e no iPhone isso não funcionava sem reabrir o app, porque o Safari guarda o "não" até a página recarregar. Agora a mensagem diz pra liberar **e reabrir o app**, nos 4 idiomas.

### Notas
- Os testes automáticos passaram a rodar também no **motor do Safari** (o WebKit, o mesmo de todo navegador do iPhone), além do Chrome. Foi assim que o caso acima apareceu.

## v2026.09.22-06

### Corrigido
- **Pedido que você já tratou não volta mais como card ao reabrir o app sem sinal.** Com o **Disponível offline** ligado, quem tratava pedidos no modo avião, fechava o app e o reabria via os **mesmos pedidos** de novo, enquanto eles continuavam na fila de envio. Dava pra decidir outra vez: o placar contava de novo e o Waze recebia as duas decisões quando o sinal voltava. Isso vale também pro pedido tratado **com** sinal pouco antes de a rede cair.
- **Fechar o app sem sinal logo depois de tratar um pedido não perde mais a decisão.** Se você fechava durante os segundos do "Desfazer", a decisão podia sumir com o placar já contado, e o pedido voltava na abertura seguinte. Agora ela vai direto pra fila de envio.
- **Ao reabrir com sinal e ainda com decisões esperando envio**, os pedidos que estão sendo enviados naquele momento não aparecem mais de novo na fila enquanto o envio termina.
- **"Restam" conta certo depois de reabrir:** os pedidos esperando envio já foram feitos, então não entram mais na conta.
- **A Ajuda passou a dizer tudo o que fica no aparelho.** Ela afirmava que nenhum pedido era gravado — mas, com o **Disponível offline** ligado, os pedidos e o mapa ficam guardados, e as ações esperando envio também ficam no aparelho. Agora ela diz isso, e também o que o modo dev guarda (abaixo).
- **Sair agora apaga também as capturas do modo dev.** Antes, as da memória ficavam até o app ser fechado.

### Melhorado — relatório do modo dev
- **As capturas não somem mais ao fechar o app.** Com o modo dev ligado, o número do botão sobrevive a fechar e reabrir: as capturas ainda não baixadas, o diário, as chamadas e os erros de cada abertura ficam guardados no aparelho, e o relatório mostra o que houve em cada uma — inclusive o defeito que só aparece depois de reabrir. O que fica guardado sai ao **baixar o diagnóstico**, ao **desligar o modo dev**, ao **sair do app** ou depois de **24 h**.
- **Um alerta novo avisa quando um pedido que está esperando envio aparece de novo como card.**
- **O resumo mostra a fila de envio em números**: quantos pedidos, se algum aparece repetido e há quanto tempo o mais antigo espera.

### Notas
- Quem não liga o modo dev não guarda nada a mais no aparelho.

## v2026.09.22-05

### Melhorado — relatório do modo dev
- **Cada captura pelo botão agora confere os alertas naquele instante.** Antes, os alertas só eram conferidos quando o relatório era gerado — e ele costuma ser gerado depois, com o menu de Filtros aberto, quando parte dos alertas fica cega. O relatório passa a dizer, logo no resumo, o que estava errado **no momento em que você tocou no botão**.
- **Cada captura diz se havia um pedido montado** por baixo do que estava na tela, e não só a camada de cima.
- **O diário anota quando a tela de carregamento aparece e some**, e o instante em que o primeiro pedido ficou pronto. Só nessas mudanças — nunca a cada pedido tratado.

### Notas
- Nada muda na tela: tudo isso só aparece no relatório do modo dev.

## v2026.09.22-04

### Corrigido
- **Reabrir o app sem sinal não fica mais parado no "carregando".** Com o **Disponível offline** ligado, quem fechava o app e o abria de novo sem rede via a tela de carregamento para sempre — e os pedidos guardados estavam ali, prontos, só que **por baixo** dela. Agora o primeiro pedido aparece normalmente, com o mapa guardado.

### Melhorado — relatório do modo dev
- **Um alerta novo avisa quando a tela de carregamento fica por cima de um pedido já aberto.** No relatório deste defeito, o resumo dizia só "carregando", e foi preciso vasculhar o arquivo pra achar o pedido escondido.

## v2026.09.22-03

### Corrigido
- **O mapa guardado aparece sem sinal mesmo quando a preparação foi interrompida.** Se o sinal caía no meio do "Preparando…" — o normal na estrada, que é pra onde o offline existe —, os pedaços de mapa que **já tinham sido guardados** ficavam no aparelho mas não apareciam: a parte do app que serve o mapa só ficava sabendo deles quando a preparação chegava ao fim. Agora ela fica sabendo aos poucos, durante a preparação, e sempre que ela para, seja qual for o motivo.
- **Desligar o offline, ou sair, limpa também a memória da parte do app que serve o mapa.** Ela seguia lembrando os endereços dos pedaços de mapa já apagados — que dizem onde ficam os pedidos — até o Android adormecê-la.

### Melhorado — relatório do modo dev
- **O relatório passa a dizer sozinho quando o offline falhou**, com dois alertas novos: foto escondida pelo aviso "precisa de sinal" embora tivesse chegado, e pedaço de mapa guardado que falhou mesmo assim. Foi esse segundo alerta, ainda sendo escrito, que achou o defeito acima.
- **Cada captura diz se havia rede** e em que pé estava o offline naquele momento, e o diário anota a hora em que o sinal **caiu** e em que **voltou**.
- **Uma seção própria do offline**, só pra quem o ligou: quantos pedidos e pedaços de mapa estão guardados, de quando, e quais falharam.
- **A parte do app que serve o mapa offline responde por si** no relatório: se acabou de ser reiniciada pelo Android, se já sabe o que está guardado, e quantos pedaços de mapa entregou do aparelho.
- **Com o modo dev ligado, a lista de carregamentos da página vai até 1000** (o navegador para em 250). E o relatório avisa quando a lista encheu, em vez de parecer que nada mais foi carregado.
- **Falha de envio sem sinal parou de virar erro no relatório.** No modo avião ela é o esperado — no último relatório eram 16 das 64 anotações —, e a hora certa já está no diário.
- **O relatório dizia que a foto ampliada estava fechada em toda captura**, mesmo com ela aberta. Corrigido.

### Notas
- Além do mapa acima, nada muda na tela. Quem não ligou o **Disponível offline** nem o modo dev não percebe diferença nenhuma.

## v2026.09.22-02

### Corrigido
- **A foto dos pedidos de "Nova foto" volta a aparecer sem sinal.** Com o **Disponível offline** ligado, o app guardava as fotos no aparelho — e, ao ficar sem rede, **escondia** todas elas atrás do aviso "A foto precisa de sinal", sem nem tentar abrir. O aviso agora só aparece quando a foto **realmente** não veio; quando ela está guardada, ela aparece e o ✕/✓ ficam liberados.
- **A preparação guarda a foto CERTA nos pedidos de foto.** Quando o local já tinha outras fotos, ela guardava a primeira do local — e não a que está sendo decidida. Sem sinal, o card abria justamente na foto que tinha ficado de fora. Medido numa fila real: 13 de 76 pedidos de foto eram assim.
- **Abrir o app já sem sinal mostra as fotos guardadas.** Se o app fosse fechado — ou o Android o encerrasse em segundo plano — e reaberto sem rede, os pedidos voltavam mas as fotos não: todo card de foto dizia "A foto precisa de sinal".
- **O mapa guardado não some mais depois de uma pausa.** O Android "adormece" a parte do app que serve o mapa offline quando ela fica meio minuto parada — e ela acordava sem lembrar quais pedaços do mapa estavam guardados. Resultado: no modo avião, o mapa aparecia só com os marcadores, sem as ruas. Agora ela relê a lista toda vez que acorda.
- **Reportes com comentário e pedidos com alteração passam a ter o mapa inteiro sem sinal.** Nesses cards a área do mapa é mais baixa, e às vezes precisa de um enquadramento diferente — com pedaços do mapa que não tinham sido guardados. A preparação agora guarda o que qualquer altura de card vai pedir.
- **O ✕ e o ✓ não destravam mais sozinhos num card sem foto.** Terminar a ação do pedido anterior liberava os dois botões de volta, e dava pra decidir uma foto que não estava na tela.
- **O pedido mandado pela conversa mostra a foto certa.** Num pedido de "Nova foto" (ou de foto denunciada), o colega recebia a **primeira** foto do local — uma que o local já tinha — em vez da foto sobre a qual você estava perguntando. Agora vai a mesma foto que o card mostra.
- **O número no botão do modo dev conta só as capturas que você fez.** Ele somava as capturas que o próprio modo dev faz sozinho quando um arraste passa do ponto de decisão, então o primeiro toque já mostrava 2. As automáticas continuam indo no relatório; só não entram mais no número. O aviso ao desligar o modo dev conta a mesma coisa.

### Notas
- A preparação do offline guarda **cerca de 40% mais pedaços de mapa** do que antes (medido na fila real: de 221 para 313). É o preço de o mapa sair certo nos cards com comentário; o aumento acontece uma vez, na preparação.
- **Pra todo mundo, com ou sem o offline:** nos pedidos de foto, o app agora pré-carrega a foto que o card vai mostrar (a nova ou a denunciada), e não a primeira do local.
- Com o offline ligado, a tira de miniaturas da foto ampliada deixa de baixar uma segunda cópia de cada foto.
- Fora isso, nada muda pra quem não ligou o **Disponível offline**.

## v2026.09.20-06

### Adicionado
- **O que você fez não se perde mais quando a rede some.** Se você rejeita ou marca como lido e a conexão falha, o pedido agora fica guardado no aparelho e **sai sozinho quando a rede voltar** — você não precisa fazer nada, nem lembrar de nada. Enquanto espera, um selinho discreto no canto diz quantos estão na fila ("3 esperando envio"), e ele some sozinho quando o último sai.
- **A fila sobrevive a fechar o app.** Você pode tratar 40 pedidos numa sombra de conectividade, fechar tudo, e eles continuam lá quando abrir de novo.
- **Funciona em túnel, elevador, estrada e metrô** — qualquer lugar em que o sinal oscila. Não é um "modo offline" que você liga: é como o app passa a se comportar sempre.
- Vale também para o **rejeitar em lote** (o botão que aparece quando o mesmo autor tem vários pedidos).

### Corrigido
- **O placar parou de voltar atrás.** Até aqui, quando o envio falhava por rede, o número que você tinha acabado de somar era **desfeito uns 5 segundos depois**, com o card já fora da tela e você já no próximo pedido — e a ação era simplesmente descartada. Agora o número fica, porque o trabalho foi feito: só não saiu ainda.
- **O app parou de insistir onde não há rede.** Sem sinal, cada ação tentava três vezes (a original e duas repetições, com 1,5s e 3,5s de espera) antes de desistir. Agora ela percebe que está sem rede e guarda na primeira. Efeito colateral bem-vindo para quem usa dados móveis: **em sombra de conectividade o app passa a gastar menos dados que antes**, não mais.

### Notas
- Erro que **não é de rede** continua se comportando como sempre (o número volta atrás e o app avisa) — só a falta de conexão vai para a fila.
- Pedido já tratado por outro editor enquanto você estava offline conta normalmente como resolvido, do mesmo jeito que já contava online.
- O **"Sair"** apaga a fila junto com o resto, como tudo que fica no aparelho. Sair com a fila cheia descarta o que ainda não foi enviado.
- O app **não fica perguntando à rede de tempos em tempos** — ele só reage ao navegador avisando que a conexão voltou, e a cada vez que você abre o app.

## v2026.09.20-05

### Corrigido
- **O relatório do modo dev voltou a saber há quanto tempo o app existe neste aparelho.** O campo que registra isso nunca era gravado — a função que o escreve foi criada em 18/09 sem nenhuma chamada, então "nascimento" e "idade do armazenamento" saíram **em branco em todo relatório** desde então. Agora são carimbados ao abrir o app.
- **Por que isso importa para quem está perdendo a sessão a cada poucos dias:** existem duas causas com sintoma idêntico — ou a sessão do Waze expirou mesmo, ou o navegador apagou todo o armazenamento sozinho (o Safari faz isso após 7 dias sem você abrir o site, e **isenta quem instalou o app na tela inicial**). Os consertos são opostos: recarregar os cookies num caso, instalar o app no outro. Como o apagamento leva junto o registro que provaria o apagamento, a única evidência possível é a **idade** do armazenamento contradizer o uso — um carimbo de ontem em quem usa o app há um mês. Era exatamente essa evidência que estava faltando.
- Nada muda na tela. O carimbo continua saindo no **"Sair"**, junto com o resto.

## v2026.09.20-04

### Melhorado
- **O ponto no botão de Filtros agora te leva ao que você destravou.** Antes ele avisava que havia conquista nova e, ao tocar, abria o modal na aba **Filtros** — você tinha que perceber que existem abas, adivinhar qual, e achar a célula marcada entre 16. Agora o toque abre direto no **Histórico**, rolado até a novidade, com ela piscando. É o mesmo comportamento que o aviso de desbloqueio do Desfazer sempre teve.
- Vale para **conquista e para patente** (que não tem célula na vitrine, e por isso ficava sem alvo), e para **várias de uma vez** — todas piscam, e a rolagem para na primeira.
- **Acontece uma vez por novidade.** Abrir a aba apaga o ponto, então o toque seguinte abre Filtros normalmente. E o atalho "Filtros" do ícone do app (segurar o ícone) nunca desvia: ali você pediu Filtros explicitamente.
- Quem usa **movimento reduzido** continua sendo levado à aba certa e rolado até o alvo — só não vê o pulso.

### Corrigido
- **O aviso do Desfazer não pisca mais na aba errada antes de trocar.** Ele esperava a lista de países chegar do Waze antes de ir para Preferências — em rede ruim isso era mais de um segundo olhando a aba Filtros, e só então a tela saltava. Agora troca na hora, sem esperar rede.

## v2026.09.20-03

### Alterado
- **O próximo card volta a aparecer sem efeito nenhum.** Ele já tinha perdido o movimento na versão anterior; agora perdeu também o esmaecido de 140ms que tinha ficado para avaliação. O card aparece pronto: no lugar, do tamanho final e opaco desde o primeiro quadro.

### Corrigido
- **E com isso some de vez o "pisca" do card de baixo.** Enquanto o card da frente estava esmaecido, dava para enxergar a foto e o nome do *próximo* pedido através dele por uma fração de segundo — o que parecia o app travando para carregar. Sem esmaecido não há o que atravessar.

## v2026.09.20-02

### Alterado
- **O próximo card parou de nascer com movimento.** A entrada era uma "mola" de 280ms: o card deslizava, começava menor e crescia até o tamanho final, passando um pouco além antes de assentar. Media 233ms de card se mexendo na frente de quem já estava decidindo o próximo pedido. Ficou só um esmaecido curto — que saiu na versão seguinte.

### Corrigido
- **O tique ao confirmar um card ficou mais curto** (de 12ms para 8ms). É o sinal mais frequente do app — um por pedido tratado —, então o que passa despercebido num toque isolado vira presença constante no ritmo do swipe. (Só no Android: o iPhone não vibra em site nenhum.)

## v2026.09.20-01

### Adicionado
- **O próximo pedido aparece por baixo do atual.** Ao arrastar um card, o de baixo é o pedido que vem a seguir — não mais o fundo vazio da tela. Ideia de um colega, pelo paralelo com o Tinder. Ele é só visual: não dá para tocar, arrastar nem alcançar pelo teclado, e não custa nenhuma requisição a mais (o app já buscava esse pedido adiantado).

### Corrigido
- **O botão "Desfazer" deixava o card morto.** Desfazer devolvia o pedido para a fila, mas o aviso continuava na tela e os três botões (✕ ↑ ✓) ficavam desabilitados — só recarregando o app dava para sair disso. Arrastar continuava funcionando, o que é o motivo de isso ter passado tanto tempo sem ninguém ligar uma coisa à outra. Junto com ele voltaram **cinco conquistas** que tinham ficado inalcançáveis pelo mesmo defeito.

## v2026.09.18-05

### Corrigido
- **O relatório do modo dev não media a sessão de quem já estava logado.** O registro de sessões estreou na versão anterior, mas ele só carimba quando você *entra* — e quem já estava dentro não entra de novo. Na prática: o relatório ia mostrar a queda, sem mostrar quanto tempo a sessão tinha durado, que é exatamente o número que se está tentando descobrir. Agora, ao abrir o app com sessão já ativa, fica registrado que ela existia — e a duração contada a partir daí aparece como **"pelo menos tanto"**, nunca como medida exata, para não afirmar um número que ninguém mediu.
## v2026.09.18-04

### Melhorado
- **Todas as opções de "Ordenar por" ganharam ícone.** Antes só "perto de casa", "perto do trabalho" e "perto de mim" tinham (🏠 💼 📍), e as duas por data não tinham nada — cinco itens na mesma lista, três com ícone e dois sem. Agora são 🆕 mais recentes e ⏳ mais antigos.
- **E os rótulos ficaram mais curtos**: "Mais recentes" no lugar de "Mais recentes primeiro". O "primeiro" repetia o que o próprio campo já diz ("Ordenar por"), e era ele que não deixava o ícone caber nas telas mais estreitas.

### Corrigido
- **Em francês, "mais antigos" não cabia no seletor** em telas de 280px (tipo o Galaxy Fold dobrado) — o texto era cortado no meio. Ninguém tinha relatado; apareceu ao medir a mudança acima.

## v2026.09.18-03

### Corrigido
- **O app podia tratar um pedido e apagar outro da fila.** O card que você vê é sempre o primeiro da fila — mas quando a próxima página de pedidos chegava, o app reordenava a fila **por baixo do card**. A partir daí o pedido que você rejeitava ou marcava como lido era o da tela, enquanto o que saía da fila era outro: o seu voltava na sua frente depois, e o outro sumia sem ninguém tratar. Acontecia em qualquer ordenação — mais recentes, mais antigos ou perto de casa/trabalho/GPS. Agora a fila é reordenada quando o card sai da tela, e não embaixo dele.

### Melhorado
- **Mudar só a ordenação ficou instantâneo, e para de trazer de volta o que você pulou.** Antes, aplicar qualquer coisa no modal de Filtros jogava a fila fora e buscava tudo de novo no Waze — mesmo quando você só tinha mudado "mais recentes" para "mais antigos", que é ordenar no próprio aparelho. Além da espera, a fila refeita devolvia os pedidos que você já tinha pulado. Agora trocar só a ordem reordena na hora, sem ir à rede. Mudar qualquer filtro de verdade (tipo, país, categoria, não lidos…) continua buscando, como deve.
- **O pré-carregamento das próximas fotos voltou a mirar no card certo.** Ele escolhe o que baixar olhando o próximo da fila, e roda uma vez por card. Como a fila mudava depois disso, ele baixava fotos que não iam aparecer e deixava de baixar a que ia — gastando dados do seu celular para, no fim, você ainda esperar a foto carregar.

## v2026.09.18-02

### Melhorado
- **O diagnóstico agora responde "há quanto tempo", em vez de perguntar.** Dois editores relataram precisar recarregar os cookies a cada poucos dias, e ninguém — nem eles — sabia o intervalo de verdade: memória de duração é o que ninguém tem. O relatório do modo dev passou a guardar, **no aparelho**, a data de cada entrada e de cada queda de sessão, e a entregar a conta pronta: quanto durou cada ciclo, em horas, e por qual motivo terminou.

  Junto vem o retrato do ambiente que decide se isso é problema do app ou do navegador: **se o app está instalado na tela inicial ou aberto no navegador**, qual o motor, e se o armazenamento está mesmo persistindo. Isso importa porque o Safari **apaga todos os dados de um site depois de 7 dias sem você abrir** — e quem instala na tela inicial fica de fora dessa regra. O sintoma é idêntico ao de uma sessão expirada, e a causa e o conserto são outros.

  O relatório também avisa sozinho quando vê um desses três: a sessão caiu duas ou mais vezes em menos de 72 h; o aparelho está num navegador que apaga por inatividade e o app não foi instalado; ou o token não está sendo guardado (navegação privada, cookies bloqueados, armazenamento cheio).

  **Nada disso sai do seu aparelho** a não ser que você mesmo gere e envie o relatório, e o registro não guarda nome de local, de quem enviou o pedido, nem o seu token — só datas, o caminho de entrada (extensão, cookies ou pareamento) e o motivo da queda. Sai inteiro quando você usa o "Sair".

## v2026.09.18-01

### Corrigido
- **O Street View abria no lugar errado em quase um terço dos pedidos.** O mapa em tela cheia se enquadra pra caber TUDO na tela — o local, os pontos de entrada, a posição proposta, o duplicado —, e o botão do Street View estava usando o meio desse enquadramento como se fosse o local. Não era: medido em 9.997 pedidos de 12 países, em **3.085 (31%)** esse ponto cai fora do local, tipicamente porque um ponto de entrada puxa a moldura, e num caso ele estava a **3,6 km** dali.

  Agora, enquanto você não mexe no mapa, o Street View abre **no pedido**. Depois que você arrasta ou dá zoom, continua abrindo onde você está olhando — inclusive pra ver a posição proposta de um pedido de movimento: arraste até lá e abra de lá.

  O ganho foi medido no Street View de verdade, não estimado: em 849 casos dos 12 países, a distância entre a câmera e o local caiu de **79 m para 30 m** na mediana, e o pior caso de **10.885 m para 393 m**. Na prática é a diferença entre olhar um muro qualquer e conseguir ler o nome na fachada. Em 321 casos melhorou, em 279 ficou igual e em 1 piorou — um parque onde nenhuma das duas mostra coisa alguma.

## v2026.09.17-02

### Corrigido
- **O app abria carregando 67 KB a mais do que precisava.** O HTML minificado era gerado e commitado desde agosto, mas **a raiz nunca o serviu** — o servidor entregava o arquivo comentado, de 182 KB. Agora entrega o minificado: **42,8 KB → 23,9 KB comprimidos**, que é o que de fato viaja. Em 3G isso mede −388 ms no primeiro conteúdo na tela e −1 s no carregamento completo. Nada mudou na aparência nem no comportamento: é o mesmo HTML, sem os comentários de desenvolvimento.

## v2026.09.17-01

### Adicionado
- **Street View a partir do mapa ampliado.** No mapa em tela cheia apareceu um botão no canto de baixo à direita que abre o Street View **no ponto que você está vendo** — se você arrastou até a esquina pra entender qual é a entrada, é a esquina que abre, não o centro do local. Responde "esse lugar existe mesmo?" sem sair do pedido.

## v2026.09.16-01

### Melhorado
- **O aviso de conquista parou de atrapalhar.** Antes, destravar uma conquista abria um banner dourado por 20 segundos e jogava confete por cima da foto do pedido — o mesmo aviso do desbloqueio do Desfazer, e ele cobria o placar inteiro enquanto durava.

  Agora aparece só um **pontinho** sobre o ícone de filtros no topo. Nada tapa nada, nada tem prazo para sumir, e você repara quando reparar.

  A comemoração acontece onde ela não atrapalha: ao abrir *Filtros → Histórico*, a conquista nova aparece destacada com a marca **nova**, e o pontinho some. Na próxima vez que você abrir, o destaque já saiu.

  **O banner dourado com confete voltou a ser exclusivo do desbloqueio do Desfazer** — que acontece uma vez só na vida e abre uma porta de verdade (leva direto ao interruptor). Conquista não pede ação nenhuma: é só reconhecimento.

---


## v2026.09.15-01

### Melhorado
- **Os números agora aparecem crus, sem ponto nem vírgula de milhar.** `1430`, não `1.430` — em qualquer idioma. Vale para o placar do topo, as linhas da aba *Histórico*, o cartão da patente, as estatísticas do seu perfil e a imagem do Resumo do mês.

  O motivo: número cru se lê igual em todo lugar. Quando o app mistura convenções, `1.430` é mil e quatrocentos para um brasileiro e **um vírgula quatro** para um americano — e não havia como o app acertar os dois ao mesmo tempo.

  **Distâncias e datas não mudam**, e a diferença não é detalhe: em `1,2 km` o separador é conta, não estilo. Tirá-lo faria `1.2 km` ser lido como 1200 m.

---

## v2026.09.14-04

### Adicionado
- **Patentes e conquistas, na aba *Histórico*.** Uma escada de seis degraus pelo total de pedidos que você já tratou — de **🧤 Aprendiz** a **🏛️ Prefeito do Mapa**, passando por **🗑️ Lixeiro** no meio do caminho — e uma vitrine de **16 conquistas**.

  A patente aparece num cartão no topo, com uma barra até a próxima e quantos pedidos faltam. Toque em **"ver a escada"** para ver os seis degraus de uma vez, com ✓ nos que você já passou.

  A vitrine mostra o que você já ganhou e o que ainda dá pra ganhar — **as trancadas aparecem com nome e ícone**, em cinza, porque conquista escondida não é surpresa, é tela vazia. Toque em qualquer uma para ver como se ganha.

  Quando você destrava algo, aparece o mesmo aviso dourado com confete que o app já usa. **Um aviso por vez**: se você cruzar um degrau e destravar uma conquista no mesmo pedido, sai o da patente — a conquista fica lá no Histórico do mesmo jeito.

  **Nada disso sai do seu celular** e nada disso é enviado a lugar nenhum: é lido do histórico que o app já guardava. E **sai no "Sair"**, como todo o resto.

  Duas conquistas (**📸 Curador** e **✏️ Corretor**) dependem de aprovar foto e renomear local, que são de L6+AM — para quem não tem esse acesso elas simplesmente não aparecem, e a contagem vira "de 14". Cadeado que nunca abre não é desafio, é beco sem saída.

  Nada aqui cobra nada de você: **não há sequência viva, não há "você vai perder" e não há ranking**. A "Semana cheia" (7 dias seguidos) é conquista de uma vez na vida, não um contador que zera.

### Melhorado
- **O histórico passou a guardar em que estado e país você trabalhou.** É o que faz funcionar o **🗺️ Andarilho** e o **🌍 Viajante** — e é o mesmo dado que faltava para o **Resumo do mês** mostrar o "onde", que fica pra uma próxima. Dias anteriores a esta versão não têm essa informação e simplesmente não contam; nada foi perdido.

---

## v2026.09.14-03

### Corrigido
- **As imagens do Waze não vão mais sumir quando ele mudar de endereço.** Hoje de manhã a sua foto de perfil apareceu quebrada porque o Waze passou a servi-la de um endereço novo, que não estava na lista de endereços autorizados do app — e o navegador a barrou sem avisar ninguém.

  Consertar aquele endereço resolveu aquele caso. O risco que sobrava era o mesmo acontecer com as **fotos dos locais**, que é o que você olha para decidir cada pedido. Agora a autorização vale para **qualquer endereço do Waze**, então uma mudança desse tipo deixa de quebrar o app.

  Isso vale só para **imagens**, que não executam nada. O envio de dados continua restrito endereço por endereço, como antes.

---

## v2026.09.14-02

### Adicionado
- **Ordenar a fila por perto de você.** Em *Filtros*, "Ordenar por" ganhou três opções: **🏠 Perto de casa**, **💼 Perto do trabalho** e **📍 Perto de mim (GPS)**.

  Casa e trabalho vêm do **seu perfil no WME** (o mesmo endereço que você cadastrou lá), então essas duas funcionam **sem pedir localização nenhuma**. Se o seu perfil não tiver um deles, a opção simplesmente não aparece.

  O **GPS é opcional e só é pedido quando você escolhe** essa opção — nunca ao abrir o app. A localização **aproximada já basta** para ordenar, e é ela que o app pede: ordenar uma fila não precisa de precisão de rota. Se você negar (ou já tiver negado antes), a ordem volta sozinha para "Mais recentes primeiro" e o app diz o porquê, em vez de ficar num filtro que não faz o que promete. A sua posição **não é guardada**: ela vale só enquanto o app está aberto, porque amanhã você está em outro lugar.

  Por que isso muda alguma coisa: medido na fila real de um editor com 374 pedidos do Brasil inteiro, ordenar por casa traz **apenas 2 dos 20 primeiros** que você veria na ordem normal. Eram 19 pedidos a menos de 100 km — os que você talvez conheça de verdade — enterrados numa lista por data.

  Pedido sem coordenada vai para o **fim** da fila, e não para o começo.

---

## v2026.09.14-01

### Corrigido
- **A sua foto de perfil aparecia quebrada no topo do app.** No lugar dela vinha aquele ícone de imagem rasgada, em todas as telas.

  O Waze mudou o endereço de onde a foto de perfil é servida. O app mantém uma lista de endereços autorizados a carregar imagem (é o que impede uma página de puxar conteúdo de qualquer lugar), e o endereço novo não estava nela — então o próprio navegador barrava a foto antes mesmo de tentar baixá-la. Nada aparecia no servidor pra denunciar: quem via era só quem usava o app.

  O endereço novo foi autorizado, e o antigo continua valendo (quem entrou antes da mudança segue com a foto). Além disso, **se a foto falhar por qualquer motivo daqui pra frente, ela some em vez de virar ícone quebrado** — que é exatamente o que o app já fazia pra quem não tem foto no perfil.

---

## v2026.09.13-01

### Adicionado
- **Resumo do mês para compartilhar.** Na aba *Histórico* (em Filtros e Preferências), quando o mês tem pedido tratado, aparece o botão **Compartilhar meu resumo de setembro**. Ele monta, no seu aparelho, uma imagem pronta pra mandar no grupo: quantos pedidos você limpou no mês, rejeitados e lidos, o dia mais forte, os dias ativos e um gráfico dia a dia — com o QR do app no canto, pra quem perguntar "que app é esse?". Onde o celular compartilha arquivo (Android, iPhone) há o botão *Compartilhar*; em todo lugar há *Baixar imagem*.

  Tudo sai do histórico que o app já guarda no seu aparelho: nenhuma consulta ao servidor, nada novo gravado, nada enviado a lugar nenhum. É o mês do calendário (setembro inteiro), diferente do "Mês" da tabela logo acima, que são os últimos 30 dias.

---

## v2026.09.09-02

### Corrigido
- **Os menus abriam achatados no app instalado do iPhone.** Um editor relatou: abria *Filtros e Preferências* e sobrava uma faixa fina de conteúdo entre o título e os botões, rolando por dentro. Valia para todas as janelas do app, não só essa.

  O app reserva espaço quando o teclado do celular sobe, para o campo em que você está digitando não ficar atrás dele. A conta de "quanto o teclado está cobrindo" era feita a partir do tamanho da área visível — e no app instalado do iPhone essa medida chegava errada, **sem teclado nenhum na tela**, dizendo que quase metade da tela estava coberta. Como ela só era refeita quando o teclado se mexia, e o teclado nunca aparecia, o erro durava a sessão inteira: só fechar e abrir o app resolvia.

  Agora o app só reserva esse espaço quando há de fato um campo de texto em uso, e refaz a conta assim que o campo perde o foco. Digitar continua funcionando igual — o campo segue subindo acima do teclado.

---

## v2026.09.02-02

### Corrigido
- **O "Ver +N" e o "✕ N" passaram a falar da mesma pessoa.** Um identificava o autor pelo **nome de usuário** e o outro pelo **número da conta** — dois jeitos diferentes de dizer "é a mesma pessoa", na mesma linha do card.

  Na prática ninguém tinha visto isso quebrar: medindo 2.035 autores em seis países, não houve um caso sequer de dois números com o mesmo nome. O problema é o que vem depois: **69% dos autores têm nome gerado pelo Waze** (`world_xxxxx`), e esse nome muda no dia em que a pessoa escolhe um de verdade. Quem tivesse ficha no app sumiria justamente aí, sem erro nenhum na tela.

  O número da conta não muda nunca — agora as duas coisas usam ele. O nome continua sendo o que aparece escrito.

---

## v2026.09.02-01

### Alterado
- **O selo de reincidência (✕ N) só abre a folha do autor quando ele está em vermelho E tem outro pedido na fila.**

  Atrás desse selo mora a rejeição **em lote**, que é destrutiva e não tem como desfazer depois de enviada. Enquanto o selo está cinza, o app está apenas *contando* — não acusando ninguém. Oferecer ali um atalho para rejeitar tudo de uma vez contradizia a própria diferença que a cor faz.

  A segunda condição existe porque o card que você está vendo também conta: sem ela, a folha abria oferecendo *"Ver o 1"* e *"Rejeitar o 1"* — o próprio card na sua frente, com os três botões ✕ ↑ ✓ logo abaixo.

  **Nada se perde:** a contagem continua visível, e quem quiser juntar os pedidos de alguém sem passar do limiar continua com o **Ver +N**, que só traz os pedidos para a frente da fila e não decide nada. O sublinhado pontilhado, que indica "dá pra tocar", acompanha sozinho.

---

## v2026.09.01-02

### Alterado
- **O selo rosa de autor reincidente aparece a partir de 6 rejeições, não 10.** Abaixo disso o app continua mostrando a contagem em cinza — o que muda é a partir de quando ele destaca.

  A justificativa antiga do número 10 estava desatualizada: ela dizia que uma única busca nunca trazia mais de 7 pedidos do mesmo autor, então 10 exigiria que a pessoa voltasse em outro dia. Medindo de novo nos seis países de referência, o maior lote numa única busca hoje é **30** (Espanha), com 25 em Portugal, 24 na França e 17 no Brasil — ou seja, o 10 já não garantia mais isso.

  Efeito medido em 1.967 autores: o destaque passa de 6 para 17 pessoas. Menos de 1% nos dois casos.

---

## v2026.09.01-01

### Corrigido
- **Mudanças em atributos de estacionamento e eletroposto apareciam como código.** Um pedido que altera o estacionamento mostrava `PARKING_LOT.parkingType` com `PUBLIC → PRIVATE` e `R_61_TO_100 → R_1_TO_10`, em vez de *"Tipo principal: Público → Privado"* e *"Número de vagas: 61-100 → 1-10"*.

  Os textos são **os mesmos que o Waze Map Editor usa**, em cada idioma — não são tradução nossa. Foram colhidos do próprio editor nas quatro línguas.

  Só existem dois tipos de local com atributos assim (estacionamento e eletroposto), o que foi confirmado varrendo 4.275 locais em 13 países. Nesses países, 22 de 4.898 pedidos mexem em atributo — é raro, mas quando acontece a tela ficava ilegível.

  O que o Waze não nomeia continua aparecendo de forma legível (*"Membership card"* em vez de `MEMBERSHIP_CARD`), e o que é texto livre — nome da rede de recarga, por exemplo — segue intocado.

---

## v2026.08.28-01

### Corrigido
- **A lista de autores reincidentes estava perdendo memória antes dos 30 dias que ela promete.** O card diz *"entra quem você rejeitou 2 vezes, sai com 30 dias sem rejeição nova"* — mas quem foi rejeitado só uma vez ficava numa lista com limite de tamanho, não de tempo.

  Na prática: em quem tria bastante, a primeira rejeição era esquecida por volta do **19º dia**. Aí a pessoa voltava no dia 25, era rejeitada de novo, e **não entrava na lista** — porque para o app aquela era a primeira vez. Sem erro, sem aviso.

  O limite dobrou (de 2.000 para 4.000 autores lembrados), o que cobre cerca de 38 dias de triagem intensa. Medido num celular modesto, a mudança custa **0,28 ms por rejeição** — sobre um orçamento de 8,3 ms. O espaço usado vai de 40 KB para 63 KB.

---

## v2026.08.27-04

### Adicionado
- **Dá pra mandar o pedido que está aberto pela conversa.** Você está olhando uma foto e não sabe se é a fachada ou a sala da casa: abre a conversa com quem está na mesma fila, toca no botão do pedido ao lado do campo, escreve a pergunta, e **o pedido vai junto com ela** — uma mensagem só.

  Antes o único jeito era descrever o local em palavras, ou sair do app e procurar no WME.

  Uma tirinha aparece acima do campo mostrando **exatamente qual pedido vai sair**, porque com a conversa aberta o card fica atrás dela. Dá pra tirar antes de mandar.

  Quem recebe toca no cartão e vê o pedido **em modo leitura** — sem ✕ ↑ ✓, porque ele não está na fila dessa pessoa. Quem quiser agir abre o ↗ pro WME, como já acontece com tudo que o app não decide.

  Nada disso passa pelo nosso servidor: o pedido vai pelo mesmo caminho direto que a mensagem usa. E o botão só aparece quando há pedido aberto pra mandar.

### Alterado
- **"Ver quem está na fila" volta sozinha depois de 9 dias desligada.** Quem experimentou desligar e esqueceu ficava invisível para sempre — e sem jeito de descobrir que o recurso existe, já que a pílula, que é a única coisa que o anuncia, é justamente o que foi desligado.

  A volta é silenciosa, sem aviso. Quem quiser desligar de novo desliga, e ganha outros 9 dias.

---

## v2026.08.27-03

### Adicionado
- **A conversa mostra se a mensagem chegou e se foi lida.** Como em qualquer app de mensagem: um tique quando ela sai, dois quando chega no aparelho da outra pessoa, e a palavra **Lida** quando ela abre a conversa.

  Aqui isso vale mais que no WhatsApp, e o motivo é como o app funciona: **não existe servidor guardando a sua mensagem**. O texto vai cifrado direto de um aparelho pro outro, então se a outra pessoa não estiver lá, a mensagem não fica esperando em lugar nenhum. Antes disso, ela aparecia na sua tela como se tivesse saído — e você não tinha como saber.

  Por isso existe um quinto estado que os outros apps não têm: **não chegou** — e ele diz o porquê quando o app sabe, como *"não chegou — carla_am saiu da fila"*.

  "Lida" só aparece quando a pessoa realmente abriu a conversa **com o app na tela**: conversa aberta com o celular no bolso não conta.

  Nada disso passa pelo nosso servidor — a confirmação volta pelo mesmo caminho direto que a mensagem usou.

---

## v2026.08.27-02

### Corrigido
- **As ilustrações da tela de entrada não são mais baixadas por quem já está logado.** São três imagens que explicam o app para quem chega pela primeira vez — e vinham pela rede em toda abertura, mesmo com a tela escondida.

  Eram 32 KB em 3 requisições, e o pior não era o tamanho: elas chegavam **antes** do primeiro pixel, disputando banda com o que a tela precisa para aparecer. Medido num 3G, três rodadas de cada lado: o primeiro pixel agora vem **192 ms antes** (1640 → 1448 ms).

  Quem abre o app pela primeira vez continua vendo as três normalmente.

---

## v2026.08.27-01

### Alterado
- **O app abre mais rápido: o HTML encolheu 45%.** O arquivo principal tinha 36 KB comprimidos, e **42% disso era comentário** — o projeto documenta as decisões junto do código, e isso vinha junto pela rede em toda abertura.

  Agora o navegador recebe uma versão sem comentários (20 KB), enquanto o arquivo comentado continua no repositório, que é onde ele serve. Medido num 3G com aparelho lento: o **primeiro pixel aparece 388 ms antes**, e o app fica pronto **1 segundo antes**.

  É o mesmo tratamento que o CSS e o JavaScript já recebiam.

---

## v2026.08.26-04

### Corrigido
- **A tela dos cards não se reacomoda mais ao abrir.** Na versão anterior, ao acabar com a piscada da tela de login, ela passou a ser desenhada antes de estar pronta: o esqueleto do card nascia menor, e tudo pulava de lugar quando o app terminava de carregar. Em rede lenta isso era bem visível.

  A causa: a regra de layout que dá altura ao card não valia nesse instante, então a tela nascia com 416px em vez de 730. Agora vale desde o primeiro pixel, e nada se move — medido, o deslocamento caiu de **0,19 para 0,005** num 3G, que é o mesmo nível de antes de tudo isso.

  A correção da piscada continua valendo, e quem não tem sessão continua vendo a tela de login normalmente.

---

## v2026.08.26-03

### Corrigido
- **A tela de login não pisca mais para quem já está logado.** Se você abre o app várias vezes por dia com a sessão válida, via a tela de “entrar com cookies” aparecer por um instante antes dos cards. Agora ela não aparece.

  A causa era uma corrida: o app decidia qual tela mostrar só quando o JavaScript terminava de carregar, e o navegador já tinha pintado a tela de login antes disso. Quem ganhava a corrida dependia da **velocidade do aparelho** — em computador o JavaScript ganhava por 2 milésimos de segundo, e por isso o problema nunca aparecia nos testes daqui; no celular, perdia.

  Medido com sessão válida, variando só a velocidade do aparelho: em aparelhos 8× mais lentos que um computador, a tela de login era o que ia para o primeiro pixel, todas as vezes. Agora, de 1× a 30×, os cards aparecem direto.

  A decisão passou para o mesmo lugar onde o app já decide o tema — antes do primeiro pixel, lendo o que está guardado no aparelho. **Quem não tem sessão continua vendo a tela de login normalmente**, e se a sessão estiver vencida o app volta para ela como sempre fez.

---

## v2026.08.26-02

### Alterado
- **“Filtros e Preferências” abre na hora.** Antes ele esperava o Waze responder duas vezes (a lista de países e a de estados) para só então aparecer — e como essas listas ficam guardadas depois da primeira vez, a demora era **intermitente**: acontecia uma vez por sessão e sumia depois, o que a tornava difícil até de descrever.

  Medido: o modal aparecia em **480 ms** com rede boa e em **1,3 s** com rede ruim. Agora aparece em **92 ms** nas duas. País e estado se preenchem sozinhos, mostrando *“Carregando…”* enquanto chegam. Se a rede falhar, o modal abre do mesmo jeito.

- **O app ficou 58% mais leve para carregar.** O JavaScript passou a ser minificado, como já era o CSS: de **187 KB para 78 KB** comprimidos. Num celular em rede ruim isso são vários segundos a menos para abrir.

  O gerador de QR do pareamento (12 KB) saiu do carregamento inicial — ele só é buscado quando você abre o pareamento, que a maioria dos editores nunca usa.

  Nada muda no que o app faz. É o mesmo código, entregue menor.

---

## v2026.08.26-01

### Alterado
- **Os selos do criador começam com maiúscula.** A linha passou de `L1 · app · ver +2` para **`L1 · App · Ver +2`**. Pedido de quem usa: a 10px, tudo em minúscula é difícil de varrer com o olho — a maiúscula dá onde começar.

  Vale para **todos** os selos que são palavra, não só `App` e `Site`: `Ajuda` e `Voz` entraram junto, nas quatro línguas. Capitalizar dois e deixar dois seria pior que não mexer. `L1` e `✕ 46` ficam como estão — não são palavra, são nível e contagem.

  **Não custou espaço do nome de quem enviou**, que disputa a mesma linha: medido antes de mexer, 1px no iPhone SE e zero no Pixel 7.

---

## v2026.08.25-05

### Alterado
- **O aviso da recusa automática agora some sozinho quando termina.** Ele conta os pedidos saindo — *“Rejeitando 2 pedidos de fulano…”*, depois 1 — e **fecha no instante em que acaba**. O aviso serve só para informar enquanto acontece.

  Antes ficava mais **20 segundos** na tela depois de pronto, com *“2 pedidos rejeitados — toque para desligar isto”*. Ele dizia o número **original**, então quando algum pedido falhava a frase mentia. O que falha continua voltando para a fila e reaparecendo como card — é esse o retorno real.

  Para desligar a recusa automática de alguém, o caminho é o de sempre: **o interruptor na lista de autores**, na aba Histórico.

---

## v2026.08.25-04

### Adicionado
- **A lista de autores mostra 10 e oferece o resto num toque.** Quando há mais de 10, aparece um botão *“Ver mais 13”* — com o número, para você saber se vale o toque antes de dar. Tocando, abre tudo de uma vez e o botão vira *“Ver menos”*.

  Com **10 ou menos, o botão não existe** — nada está escondido, então não há o que oferecer.

  O ganho é a altura ficar **constante**: antes a lista crescia 59px por autor (2,4 telas com 23 autores, 7 telas com 100, 35 telas com 500). Agora é sempre a mesma altura, tenha ela 11 ou 500.

  Fechar o painel devolve à lista curta — por qualquer caminho, inclusive Esc e toque fora.

---

## v2026.08.25-03

### Alterado
- **A data na lista de autores agora é a da última rejeição** — *“rejeitado há 22 dias”*, *“rejeitado hoje”* — e aparece para **todos** os autores da lista, não só para quem está no automático.

  Na versão anterior ela era a data em que você tinha ligado o interruptor, e isso não servia para nada: o que decide se o autor sai da lista é a **última rejeição**. É esse o relógio, e agora é ele que está na tela — 30 dias depois do que a linha mostra, o autor some da lista.

  Quem continua mandando pedido tem a data renovada a cada rejeição (inclusive as automáticas), então **os 30 dias só correm para quem de fato parou**.

---

## v2026.08.25-02

### Adicionado
- **A lista de autores passou a mostrar uma data debaixo de cada nome.** Corrigida logo em seguida na v2026.08.25-03, que é a versão que vale — nesta aqui a data era a da marcagem, e não a da última rejeição.

---

## v2026.08.25-01

### Alterado
- **A recusa automática não espera mais 20 segundos.** Os pedidos do autor marcado são rejeitados assim que a fila chega, e o aviso no topo **conta enquanto acontece**: *“Rejeitando 3 pedidos de fulano…”*, depois 2, depois 1. No fim ele vira *“3 pedidos rejeitados — toque para desligar isto”*.

  A espera existia pra dar chance de cancelar, mas ela começava quando **o app buscava a fila** — ou seja, sempre no meio de outro card. Vinte segundos parados sobre algo que ninguém está olhando não protegem: só atrasam.

  Uma consequência boa: **o placar agora anda junto com o envio**, em vez de contar tudo na frente. O número que você vê é sempre o que de fato foi para o Waze — antes, fechar o app no meio podia deixar o placar contando pedidos que nunca saíram.

---

## v2026.08.24-04

### Adicionado
- **Dá pra deixar o app rejeitando sozinho os próximos pedidos de um autor.** O interruptor fica na lista de autores, na aba Histórico.

  **É só o interruptor que é restrito** — a **L6 + Area Manager ou staff**, o mesmo nível que já libera excluir e aprovar foto. Todo o resto do tratamento de autor continua para **qualquer editor que usa o app**: o selo `✕ N` no card, a lista de autores com a lixeira, a folha do autor e o rejeitar em lote.

  Quando chegam pedidos de alguém marcado, eles saem da fila e um aviso aparece no topo: **“2 pedidos de fulano serão rejeitados — toque para cancelar”**. Nada é enviado ao Waze durante esses **20 segundos**. Se você tocar, tudo volta para a fila como estava.

  Passado esse tempo, o aviso muda para **“2 pedidos de fulano rejeitados — toque para desligar isto”**. Aí não há mais o que cancelar, e a única coisa verdadeira que o app pode oferecer é parar de fazer isso de novo.

  **O card não trava durante a espera.** Quando você rejeita um pedido, os três botões ficam desabilitados até a janela vencer — é você que agiu e o app espera confirmação. Aqui você não pediu nada, então continuar trabalhando no card atual não custa nada.

  Fechar o app no meio da espera **cancela**: nada é enviado pela metade, e os pedidos voltam na próxima busca.

---

## v2026.08.24-03

### Alterado
- **Nada muda para quem usa o app.** É arrumação de casa, feita antes de pendurar mais um recurso no mesmo lugar: o portão que libera excluir foto, aprovar foto e renomear local passou a se chamar pelo que ele decide (nível L6 + Area Manager, ou staff) em vez de pelo primeiro recurso que o usou. Cada um dos três continua com o seu próprio nome, todos apontando para a mesma regra — assim, se um dia um deles precisar de um nível diferente, muda só ele.

  Junto, o app ganhou um teste que faltava: até agora nada reprovava quem afrouxasse esse portão sem querer.

---

## v2026.08.24-02

### Adicionado
- **Dá pra tratar a série inteira de um autor de uma vez.** Toque no selo `✕ N` do card e o app abre uma folha com duas saídas: **ver os pedidos dele primeiro** (que só reordena a fila, sem escrever nada) ou **rejeitar os que estão na fila agora**.

  Não há tela de confirmação depois — o número vai no próprio botão e o aviso diz que começa ao tocar. Uma segunda pergunta que só repetisse o número treinaria todo mundo a tocar sem ler.

  O lote respeita **a mesma janela de Desfazer** de um card só: os três botões travam, o banner mostra a contagem regressiva, e nada é enviado antes de ela vencer. Desfazer devolve os pedidos **na ordem original** e volta para o primeiro deles.

- **No fim, o app diz o que de fato aconteceu com cada pedido** — "12 rejeitados · 2 já tratados por outro editor". Os pedidos vão um a um, e quem outro editor já tratou conta como cumprido, não como falha: é a mesma regra que o app usa quando você trata um card e alguém chegou primeiro. O que não deu certo volta para a fila.

### Corrigido
- **Depois de desfazer, os três botões do card ficavam mortos.** Valia para qualquer Desfazer, não só o do lote, e escapava porque o gesto continuava funcionando — só o caminho canônico (e o de quem usa leitor de tela, já que `disabled` também tira da ordem do Tab) é que parava de responder até o próximo card.

---

## v2026.08.24-01

### Adicionado
- **O card agora diz quantos pedidos daquela pessoa você já rejeitou.** Um selo `✕ 14` na linha do criador, ao lado do nível e da origem. Ele existe porque há um tipo de pedido que só se reconhece com memória: o mesmo autor mandando lixo semana após semana — no caso que originou isto, fotos do pacote de entrega, muitas delas com nome, endereço e telefone do destinatário no rótulo.

  O app não consegue distinguir esse autor do melhor contribuinte da fila pelos dados do pedido: medido, os dois são 100% foto, uma foto por local, e o ritmo se sobrepõe. O único sinal que separa é a **sua** rejeição repetida — e ela era jogada fora a cada dia.

  Abaixo de 10 rejeições o selo é **cinza**: o app conta, não acusa. A partir daí fica rosa, a mesma cor do ✕.

- **A aba Histórico ganhou a lista desses autores**, abaixo do seu placar, com uma lixeira para esquecer quem você quiser. A contagem entra na **segunda** rejeição, sai depois de **30 dias** sem rejeição nova, e fica **só neste aparelho** — sair do app apaga tudo.

### Alterado
- **Os selos do criador ficaram mais curtos**: `pelo app` virou `app`, `pelo site` virou `site`, e `+2 deste autor` virou `ver +2`. Não é enxugar por estética — é espaço medido. Com os rótulos antigos, o nome do criador aparecia pela metade no iPhone e sumia inteiro em telas estreitas; com os curtos, **quatro** selos cabem melhor do que três cabiam antes (81% do nome no Pixel 7 contra 62%, 66% no iPhone 14 contra 47%). A explicação completa de cada selo continua no toque longo.

---

## v2026.08.23-07

### Corrigido
- **A lista de quem está online só atualizava quando você recarregava a página.** Eram três causas, todas com a mesma assinatura: nada quebrava de forma visível, então o app achava que estava tudo bem.

  1. **A conexão morria em silêncio e o app não percebia.** Em rede móvel, atrás de NAT ou de proxy, uma conexão pode simplesmente parar de transmitir sem que ninguém avise. O app mandava um "está aí?" a cada 45 segundos mas nunca conferia se a resposta voltava — então seguia achando que estava conectado, com a lista vazia, indefinidamente. Agora ele cobra a resposta e, se ela não vem, reconecta.

  2. **Um piscar de rede apagava a lista para sempre.** A lista só é enviada quando alguém entra ou sai. Se a sua conexão engasgasse exatamente nesse instante, a mensagem se perdia e ninguém reenviava — mesmo com a conexão perfeitamente viva. Agora o app pede a lista de novo ao voltar para a tela, quando a rede volta, ao abrir a lista, e periodicamente.

  3. **Uma tentativa de reconexão infeliz encerrava todas as outras.** Se a reconexão saísse no meio da instabilidade, ela ficava pendurada esperando para sempre — e como as novas tentativas só são agendadas quando uma falha, nunca mais havia tentativa. Agora existe prazo para a conexão vingar.

  Na prática: se você trocou de app, travou o celular ou passou por um túnel, a lista se corrige sozinha ao voltar — sem recarregar.

  Reportado por [@antigerme](https://www.waze.com/user/editor/antigerme).

---

## Sem versão nova (nada muda no app)

### Melhorado
- **O projeto agora exige Node 22 ou mais novo.** Isso não muda nada para quem usa o app — é o piso de quem *roda o servidor* (VM própria) ou trabalha no código. O motivo: uma parte dos testes precisava do WebSocket que o Node já traz de fábrica, e o piso antigo obrigava a reescrever à mão o que a plataforma dá pronta. Saíram cerca de 90 linhas escritas só por causa disso, e mais 27 esperas artesanais espalhadas pelos testes.

  Quem sobe o app numa VM: se o `node -v` mostrar menos que 22, o servidor agora recusa a subir com uma mensagem clara, em vez de falhar com um erro obscuro no meio de um pedido. O README traz a instrução de instalação atualizada.

---

## v2026.08.23-06

### Corrigido
### Melhorado
- **A bateria de fluxo agora cobre a sala de presença.** Ela testava o app como máquina de estados, mas só a tela de triagem — presença vive no servidor e só existe com várias conexões ao mesmo tempo, então nenhum problema dela cabia num navegador só. Agora o teste abre conexões de verdade e cobra o que a Ajuda promete ao editor: cada pessoa aparece uma vez, ninguém aparece na própria lista, duas filas são dois lugares que não se enxergam nem conseguem se falar, crachá vencido ou de outra fila não entra, o aperto de mão da conversa chega só a quem é destinatário, quem sai some na hora, e o servidor nunca repassa o texto da conversa.

### Corrigido
- **Recarregar a página duplicava você na lista de quem está online — e você aparecia na sua própria lista.** Recarregando de novo, triplicava; seus colegas também viam você repetido, e a pílula contava errado.

  A causa: o identificador da conexão é sorteado a cada carga da página. Ele endereça uma *conexão*, não um *editor* — e enquanto a conexão anterior não fechava (o navegador nem sempre avisa que fechou), você estava na sala duas vezes, com identificadores diferentes.

  Agora quem é "a mesma pessoa" é o **nome do editor**, que vem assinado pelo servidor: entrar de novo derruba a sua conexão anterior, a lista mostra cada pessoa uma vez, e ela aponta sempre para a conexão viva — então uma conversa iniciada dali não cai num canal morto. Duas abas suas continuam sendo uma presença só, que é o que "estou triando esta fila" quer dizer.

  Reportado por [@antigerme](https://www.waze.com/user/editor/antigerme).

---

## v2026.08.23-05

### Corrigido
- **Entrar ou sair do modo treino agora fecha a foto ampliada.** Antes, uma foto aberta ao trocar de modo continuava na tela — junto com controles que pertenciam ao pedido do outro lado. Não havia como chegar nesse estado usando o app normalmente, mas era a mesma armadilha que causou os dois problemas da versão anterior, então foi fechada de vez.

### Melhorado
- **Nova bateria de testes automáticos que verifica o app como um todo, e não tela por tela.** Os dois problemas reportados na v2026.08.23-04 (a ação de foto reaparecendo ao trocar de foto durante a renomeação, e as setas do teclado mexendo na foto em vez do texto) passaram por todos os testes que existiam, porque cada um deles olhava uma tela de cada vez. Os dois só aparecem quando duas coisas acontecem ao mesmo tempo.

  A bateria nova combina os estados do app dois a dois — treino, foto ampliada, renomeação, mapa, janela do Desfazer, fila vazia, cada janela de diálogo — e depois **sacode**: troca de foto, redesenha, muda de idioma, muda de tema. Em cada combinação ela cobra que nada que grave no Waze fique alcançável onde não deve, medindo inclusive **o que sai pela rede**, e não só se o botão parece desligado. Foram 67 combinações × 6 ações. Conferida contra os dois problemas da versão anterior: reintroduzindo cada um, ela reprova.

---

## v2026.08.23-04

### Corrigido
- **Renomeando um local, trocar de foto trazia de volta os botões de apagar e aprovar foto** — e eles aparecem logo abaixo do confirmar/cancelar do nome, que é exatamente para onde o dedo está indo. São duas ações que gravam no mapa, no canto errado, na hora errada. Agora elas somem enquanto você renomeia e só voltam quando você confirma ou cancela. Trocar de foto durante a renomeação continua valendo — conferir a grafia noutra fachada é legítimo.

- **As setas do teclado trocavam a foto em vez de mover o cursor do texto.** Digitando o nome novo, usar ← → para voltar e corrigir uma letra mudava a foto do carrossel — e o cursor nem se mexia. Agora, com o foco num campo de texto, as setas são do cursor. Esc e Tab continuam fazendo o que faziam.

  Os dois reportados por [@antigerme](https://www.waze.com/user/editor/antigerme).

---

## v2026.08.23-03

### Corrigido
- **O aviso "Mandou bem!" voltou a aparecer a cada vez que a página era recarregada.** Ele é pra aparecer uma vez na vida, quando você conquista o direito de desligar o Desfazer. O que acontecia: o app avaliava a conquista *antes* de ler as suas preferências, comemorava, e a marca de "já vi este aviso" era descartada logo em seguida — então tudo se repetia na recarga seguinte, para sempre. Agora ele não comemora enquanto não souber se aquele trabalho é de antes ou de agora.

  Regressão introduzida na v2026.08.23-02 e reportada por [@antigerme](https://www.waze.com/user/editor/antigerme).

- **No celular dobrável, tocar o meio do mini-mapa não o ampliava.** A faixa com as setas do carrossel ocupa a largura toda e 44px de altura; numa tela estreita o mapa fica com cerca de 100px, e essa faixa atravessava justamente o meio dele — o vão vazio entre as setas engolia o toque. Em telas maiores nunca apareceu, porque lá o mapa é mais alto e o centro escapa da faixa.

- **A aba "Filtros" ficava menor que o alvo mínimo de toque em francês.** As três abas dividem a largura, mas a de rótulo mais longo empurrava as vizinhas: com *"Préférences"* no meio, *"Filtres"* encolhia para 41px num Galaxy Fold. Em português o problema não aparecia.

- **Quem usa leitor de tela ouvia o tipo do pedido sempre em português**, mesmo com o app em inglês, espanhol ou francês. O texto que o leitor anuncia a cada card novo não passava pela tradução — e como ele não aparece na tela, nenhuma revisão visual pegaria isso.

---

## v2026.08.23-02

### Corrigido
- **Problema de conexão fazia o "Permitir desfazer ações" voltar a ficar ligado.** E não era só a caixinha marcada: a janela de 3 segundos voltava de verdade, para quem já tinha desligado. Acontecia porque a cota que libera o desligamento dependia do seu perfil ter acabado de carregar — com a rede ruim, o app não conseguia confirmar seu nível e tratava você como se ainda não tivesse experiência, dizendo *"disponível depois que o app carregar seu perfil"*.

  Agora o app lembra o seu nível da última vez que o perfil carregou. Sair da conta apaga essa memória, como todo o resto.

- **E, no mesmo cenário, a preferência podia ser apagada de vez.** Num carregamento com a rede falhando, o app chegava a gravar as preferências antes de tê-las lido — e o seu "desligado" virava "ligado" no armazenamento, permanentemente. Agora ele não grava nada antes de ler.

  Reportado por [@antigerme](https://www.waze.com/user/editor/antigerme): *"quando o App fica com problema de conexão o desfazer volta a ficar marcado"*.

---

## v2026.08.23-01

### Corrigido
- **A aplicação insistia demais quando a conexão da presença falhava.** Se o servidor recusasse a conexão ou a rede caísse no momento errado, o aparelho tentava de novo a cada 2 segundos — sem parar, e sem nunca esperar mais entre as tentativas. Isso consumia dados do editor à toa e inflava as chamadas ao servidor. Agora a espera cresce (2s → 5s → 15s → 30s → 1min) e varia um pouco entre aparelhos, pra que uma queda não vire uma avalanche de reconexões simultâneas.

---

## v2026.08.22-08

### Removido
- **Bloquear pessoas saiu da aplicação.** Não existe mais botão de bloquear, lista de bloqueados nem nada do tipo — e o registro de quem já tinha bloqueado alguém é apagado do aparelho na primeira abertura.

  O motivo é que o recurso não tinha por que existir aqui: só entra no app editor **nível 3+ que seja Area Manager**, ou seja gente madura da comunidade. Se alguém fizer spam ou criar problema, isso se resolve no Waze, que é onde a conta existe de verdade — não numa lista local que só vale no seu celular.

  Decisão de [@antigerme](https://www.waze.com/user/editor/antigerme): *"nosso objetivo é interação/pertencimento"*.

---

## v2026.08.22-07

### Corrigido
- **Bloquear alguém podia deixar você preso com o bloqueio.** Se a pessoa bloqueada era a única na sua fila, a pílula 👥 sumia do topo — e ela é o único caminho até a lista onde fica o "Desbloquear". Não havia como desfazer. Agora a pílula fica enquanto houver alguém bloqueado.
- **O contador de mensagens novas mostrava mais do que dava para abrir.** A pílula dizia "4" e a lista mostrava 2, porque conversas de quem já saiu da fila continuavam somando — e essas não aparecem na lista, então o número nunca zerava. Reportado por [@antigerme](https://www.waze.com/user/editor/antigerme).
- **A lista dizia "Ninguém mais por aqui" com pessoas bloqueadas logo abaixo.** A frase contradizia a própria tela e fazia o olho parar antes da seção que resolvia.

---

## v2026.08.22-06

### Corrigido
- **"Conectar outro aparelho" tirava você da aplicação.** Abrir a Ajuda, tocar em "Conectar outro aparelho" e depois fechar a janela do código levava o navegador para fora do app — de volta para a página anterior, perdendo a fila carregada. Encontrado medindo, enquanto se investigava outro problema.
- **O ✕ da conversa dava erro em vez de fechar.** Tocar no ✕ mostrava "Erro inesperado" na tela e a janela ficava aberta — só o Esc, o toque fora e o voltar do aparelho funcionavam. Reportado por [@antigerme](https://www.waze.com/user/editor/antigerme).

---

## v2026.08.22-05

### Adicionado
- **Suporte ao TURN da Cloudflare (Realtime).** A conversa entre editores já funcionava com STUN na maioria das redes; o TURN cobre quem está atrás de NAT simétrico ou de firewall que bloqueia UDP. Basta configurar o app TURN no painel — o servidor pede uma credencial de curta duração por sessão e repassa ao navegador, sem que o token de API saia do servidor. Se o TURN estiver fora do ar, a presença continua funcionando com STUN.

### Corrigido
- **A conversa podia ficar dizendo "Conectando…" com as mensagens já indo e voltando.** Quem *recebe* o pedido de conversa às vezes recebe o canal já aberto — e aí o aviso de abertura, que é o que muda o estado na tela, nunca chega. O texto funcionava; o rótulo mentia, e o que tivesse sido digitado antes ficava preso sem sair.

---

## v2026.08.22-04

### Adicionado
- **Você consegue ver quem mais está na sua fila — e falar com essa pessoa.** Uma pílula 👥 aparece no topo quando há outros editores triando a MESMA fila que você (mesma região, mesmo país, mesmo estado). Toque nela e a lista mostra quem é, o nível e se é Area Manager. Toque num nome e abre uma conversa.

  A companhia já existia: dá pra notar pedidos sumindo da fila enquanto você trabalha. O que faltava era **ver**. Triar 200 pedidos sozinho e triar 200 sabendo que tem mais três pessoas do outro lado são coisas diferentes.

  **A mensagem não passa pelo nosso servidor.** Ela vai cifrada direto de um aparelho pro outro (WebRTC); o servidor só apresenta os dois. Não fica guardada em lugar nenhum — fechou a conversa, acabou, e não há histórico pra buscar depois.

  **O que o servidor sabe, e por quanto tempo:** enquanto você está conectado, o seu nome do WME, o seu nível, se você é AM e a fila escolhida. Nada disso vai pra disco, e some assim que você sai — a presença é a própria conexão aberta, não um registro com prazo.

  **O nome não sai do seu aparelho:** ele vem do Waze, conferido pelo servidor e assinado. É o que impede alguém de se apresentar na lista como um editor que não é.

  Vem **ligado**, e sai pelo interruptor "Ver quem está na fila" em *Filtros e preferências → Preferências*. Dá pra bloquear alguém pelo ✕ ao lado do nome (o bloqueio fica só no seu aparelho).

  Ideia de [@antigerme](https://www.waze.com/user/editor/antigerme): *"traz sentimento de pertencimento pois mostra que a pessoa não está sozinha"*.

### Mudado
- **O quadradinho da marca some do topo em telas estreitas depois que você entra**, devolvendo espaço ao seu nome. Antes, no Galaxy Fold, o nome do editor não cabia de jeito nenhum.

---

## v2026.08.22-03

### Mudado
- **Modo Desenvolvedor virou a primeira opção das Preferências**, e perdeu o parágrafo explicativo. Ele modifica as opções abaixo dele (fura a trava do "Permitir desfazer ações"), então precisa ser lido antes — e quem destravou o modo dev já sabe o que ele faz. Invisível pra quem nunca deu os 7 toques na versão.

---

## v2026.08.22-02

### Corrigido
- **Renomear não aparece mais em local que ainda não existe no mapa.** O Waze recusa qualquer alteração de atributo em um local que ainda é um pedido pendente — e a aplicação oferecia a opção assim mesmo. O editor abria a foto, digitava o nome certo, confirmava e levava um "Erro do Waze" genérico.

  Não era caso raro: **29% dos cards com nome** estão nessa situação (40% da fila brasileira). Medido contra o Waze real com controle — mesma operação, mesmo instante: em local pendente volta erro 406, em local já existente volta sucesso.

  Agora a plaquinha de renomear simplesmente não aparece nesses cards. Nada mais muda.

  Reportado por [@antigerme](https://www.waze.com/user/editor/antigerme): *"O Waze não permite alterar o nome do local para solicitações do tipo novo local."*

---

## v2026.08.22-01

### Corrigido
- **O selo "SEM NOME" parou de aparecer em local residencial.** Casa não tem nome — e a aplicação marcava isso como se fosse falta. Medido nos 13 países de validação, em 4.692 pedidos: **100% dos residenciais vêm sem nome** (325 de 325). Um aviso que aparece em toda a categoria não avisa nada ali; só repete o que a linha de categoria já diz, e em destaque no topo do card ele lê como alerta — convidando a rejeitar um pedido que está normal. São 15% da fila.

  Onde a falta de nome é exceção, o selo continua: estacionamento (8%), praça (8%), eletroposto (4%) — e em posto, restaurante e supermercado, onde nenhum dos 700 pedidos vem sem nome, um sem-nome segue sendo estranho de verdade.

  O endereço continua virando o título nesses casos, como antes. O que mudou é só quem recebe o alerta.

  Apontado por [@antigerme](https://www.waze.com/user/editor/antigerme): *"para a categoria Residencial isso não é candidato forte a rejeitar, é normal pois realmente não tem nome"*.

---

## v2026.08.20-03

### Corrigido
- **A medição de acesso voltou a funcionar — ela estava bloqueada pelo próprio app.** O Cloudflare injeta um script de medição em toda página, e a política de segurança do app (CSP) não o permitia. Resultado: um erro no console a cada carregamento e **nenhum dado coletado** — enquanto a tela de Ajuda já prometia *"medição de acesso sem cookies"*. O app afirmava sobre si mesmo algo que ele mesmo impedia.

  Continua **sem cookies, sem anúncios e sem rastreadores**, como a Ajuda diz. O que mudou é que a frase virou verdade.

- **A permissão tinha sido removida por engano, e a causa foi o instrumento.** A verificação que concluiu *"esse script não é injetado"* usava uma busca frouxa demais, que encontrava o **próprio comentário** do código explicando a política — o comentário virou a prova de que a permissão não servia. Remedido com busca precisa e dois controles: **10 de 10 respostas trazem o script**.

  Agora existe `tools/cf-injecao.mjs`, que mede o que o Cloudflare injeta e **se recusa a reportar** se o próprio controle falhar.

- **Os ícones não ficam mais um ano presos em cache quem roda em VM.** O servidor Node classificava cache por extensão, e `.svg` caía na regra de "conteúdo imutável" — um ano. Só que o nome do ícone é fixo: trocar o desenho e ninguém veria. No Cloudflare isso é inofensivo (quem manda é o arquivo de configuração dele); passa a valer no dia em que a aplicação rodar em servidor próprio. Agora as duas pontas dizem a mesma coisa, e um teste compara regra por regra.
- **Quem rodar fora do Cloudflare não perde mais o HSTS.** O cabeçalho que instrui o navegador a nunca voltar para HTTP estava declarado só no arquivo do Cloudflare — numa VM ele simplesmente não saía, e nada avisava. Agora o servidor Node manda os mesmos seis cabeçalhos de segurança, e um teste sobe o servidor de verdade e compara o conjunto inteiro com o que está prometido.

---

## v2026.08.20-02

### Melhorado
- **O app abre baixando 5 KB no lugar de 680.** Todo carregamento — abrir o atalho, dar F5, voltar pro app — rebaixava o site inteiro: HTML, todos os JS, o CSS. Não era por release; era toda vez.

  A causa era uma defesa velha no service worker que mandava ignorar o cache do navegador. Ela existia porque, no servidor antigo, o JS ficava um mês em cache e o F5 não pegava versão nova (e celular não tem Ctrl+Shift+R). Só que o servidor de hoje já manda "pergunte antes de reusar" em todo arquivo de código — a defesa virou redundante e ficou cobrando o preço.

  Agora o navegador pergunta, e o servidor responde "não mudou" nos arquivos iguais. **Medido no fio, com o app instalado: 680 KB → 5,2 KB por carregamento.** Quando há versão nova, o arquivo que mudou vem inteiro e o resto vem vazio: 1369 KB → 18,6 KB.

  **A atualização continua funcionando igual** — foi verificado publicando uma versão nova no meio da sessão: o app pega a nova, como antes.

### Corrigido
- **Quem roda na VM ganhou o mesmo benefício.** O servidor Node não mandava ETag, então o navegador não tinha como perguntar "mudou?" e a resposta era sempre o arquivo inteiro. Agora manda, calculado pelo conteúdo — trocar de branch ou reinstalar não faz ninguém rebaixar nada à toa. No Cloudflare isso já vinha de graça.

---

## v2026.08.20-01

### Corrigido
- **O "ver tudo" do comentário saiu, e a caixa voltou a rolar por dentro.** Ao tocar em "ver tudo", a caixa crescia até 40% da altura da tela — e isso não cabe num card que já ocupa a tela inteira. O resultado, relatado por [@antigerme](https://www.waze.com/user/editor/antigerme) com print: *"acaba aparecendo uma rolagem no card e o 'VER MENOS' acaba não aparecendo"*. Pior que o incômodo: **card que rola perde o arrastar para cima**, que é o "pular".

  Agora o comentário é uma **janela de linhas inteiras** (3 na maioria dos aparelhos, 2 nos estreitos, 1 no celular deitado) e o resto se lê **rolando dentro da própria caixa**. A altura do card não muda mais com o tamanho do texto, e o "ver tudo" — que ainda por cima pousava em cima da 3ª linha, tapando palavra — deixou de existir.

  Medido nos 5 aparelhos × 4 idiomas × 7 tipos de card e nos 51 pedidos reais dos 6 países: **nenhum card rola**, com comentário de qualquer tamanho, incluindo o maior que existe na base (717 caracteres).

### Melhorado
- **Nas telas estreitas o comentário passou de 1 para 2 linhas, e quem paga é a foto.** No Galaxy Fold a caixa mostrava uma linha só — e o esmaecido que avisa "tem mais texto" tem 24 pixels de degradê, mais que a própria linha de 19: a única linha visível saía meio apagada, o aviso comendo o que você foi ler. Com 2 linhas a primeira fica limpa e o degradê pousa na segunda, que é como ele deve parecer. O espaço vem do piso da foto, e só no card que tem comentário.
- **O esmaecido de borda agora encolhe junto com a caixa** (40% dela, no máximo 24px). No celular deitado, onde só cabe uma linha, ele simplesmente não aparece — ali a foto fica ao lado do texto, em outra coluna, e não tem como ceder altura.

---

## v2026.08.19-02

### Melhorado
- **O comentário do reporte não rola mais — ele corta, e você toca para ver o resto.** Rolagem dentro do card disputa com o arrastar para cima (que é "pular"), e agora **nenhum aparelho rola nada**, com comentário de qualquer tamanho.

  Antes, num Galaxy Fold a caixa encolhia até sobrar **10 pixels de altura para uma linha de 19** — você via meia linha e rolava de meia em meia, com 10 caracteres ou com 200. Não era falta de espaço: o card ocupava 460px numa janela de 653.

  Agora o texto para em 3 linhas (2 nas telas mais apertadas, 1 no Fold e no celular deitado) e ganha um **"ver tudo"**. Medido em 264 comentários reais de 13 países: a mediana tem 30 caracteres, e nos cinco aparelhos testados **nada rola nem com o maior comentário que existe na base** (717 caracteres).

  Pedido de [@antigerme](https://www.waze.com/user/editor/antigerme): *"quero evitar ao máximo ter rolagem no card, realmente quero a aplicação ao máximo possível funcional"*.

---

## v2026.08.19-01

### Sem mudança visível
- Correção de documentação e de teste. Nada muda na tela — a versão sobe só porque qualquer alteração em arquivo do site obriga a trocar o cache, mesmo quando é comentário.

  O que foi corrigido: o projeto afirmava que o texto livre dos reportes "quase sempre vem vazio", com base em 17 pedidos. Medido em **438 reportes de 13 países**, 60% trazem texto — e nos dois tipos mais comuns é a informação principal: **"Informações erradas" 94%**, **"Local fechado" 86%**. Quem cair num sem texto continua vendo só o motivo, porque aí realmente não há o que mostrar.

  A fixture de teste do card de reporte passou de 213 para **717 caracteres** — o maior comentário real medido, com quebra de linha —, então as verificações de layout que já existiam passam a rodar contra o pior caso de verdade.

---

## v2026.08.18-04

### Corrigido
- **O botão de aprovar foto não respondia ao toque.** A etiqueta com o nome do local, que entrou hoje, ficava por cima dele — invisivelmente: a caixa da etiqueta ocupa a largura toda, mesmo com o texto curto, e engolia o dedo. Valia para aprovar e para excluir. Relatado por [@antigerme](https://www.waze.com/user/editor/antigerme) com print de um pedido que ele queria aprovar e não conseguia.
- **A etiqueta também cobria a tira de miniaturas** em locais com duas ou mais fotos. Agora ela sobe junto com a tira, como os outros controles de baixo já faziam.

---

## v2026.08.18-03

### Corrigido
- **O nome do local aparecia duas vezes ao corrigi-lo.** A etiqueta sobre a foto e a linha "Antes:" mostravam a mesma coisa. Ficou só a etiqueta — ela flutua sobre a foto e não ocupa espaço, então a foto ganhou **30 pixels** de volta em todo aparelho. Reparado por [@antigerme](https://www.waze.com/user/editor/antigerme) na primeira vez que usou de verdade.

  A etiqueta devia sumir enquanto você digita, e não sumia: uma regra de estilo nossa vencia a que esconde elementos. Agora ela fica de propósito, como referência do nome antigo — e virou rótulo, não botão.

---

## v2026.08.18-02

### Adicionado
- **Dá para corrigir o nome do local sem sair do app.** Ao ampliar a foto de um pedido, o nome do local aparece embaixo. Toque nele, corrija e pronto — a gravação vai para o Waze depois dos 3 segundos de "Desfazer", como qualquer outra ação.

  Nasceu de um relato de um editor nível 6: às vezes chega uma foto boa de fachada e, olhando para ela, dá para ver que o nome cadastrado está errado — `Odontodente Consultório` onde a placa diz `Odontodente Sorriso`. Até agora o único caminho era abrir o Waze Map Editor no meio da triagem.

  **A foto continua na tela enquanto você digita**, e isso não é detalhe: ela é a prova do nome. A primeira versão usava uma folha deslizando de baixo e, medindo com o teclado aberto, sobravam 7 pixels de foto num Galaxy Fold — a placa ficava coberta justamente enquanto você a copiava. Por isso a edição acontece na própria linha do nome, e a foto encolhe para o espaço que sobra: 301 pixels no Fold, 513 num Pixel 7.

  Só aparece para **nível 6 com área gerenciada, ou staff** — o mesmo grupo que já pode excluir foto por aqui. No modo treino não aparece, porque treino não escreve. E vale só para corrigir nome que já existe: batizar local sem nome continua sendo assunto do WME.

---

## v2026.08.18-01

### Adicionado
- **Quando duas versões de um texto parecem iguais, o app marca o que mudou.** Nos pedidos de alteração, o card mostra o valor antigo riscado e o novo ao lado — e pra quase tudo isso basta: `Bom Atacarejo` → `Strapasson` se lê num piscar. Mas há um caso em que o olho não tem onde se agarrar:

  ```
  Aeroport Josep Tarradellas Barcelona - El Prat T1
  Aeroport Josep Tarradellas Barcelona - El Prat T2
  ```

  Duas linhas do mesmo tamanho, um caractere de diferença. Agora esse caractere aparece destacado dos dois lados, e o resto do texto continua como sempre.

  Só acende quando a diferença **não muda o tamanho** do texto — foi isso que a medição em 453 alterações de 13 países mostrou separar o difícil do óbvio. `Car Park` → `Car Parkuuuu` cresce e você vê; `Terminal 2F` → `Terminal 2C` não cresce e passa batido. Dispara em cerca de 1 em 10 alterações de texto; nas outras 9 a linha sai exatamente como antes.

  Em texto longo, o app mostra a vizinhança da diferença em vez do começo da frase (`…Barcelona - El Prat T1`). Isso conserta de quebra um problema que já existia: em tela estreita o card cortava o nome **antes** da parte que decide, então `T1` e `T2` apareciam idênticos. O valor completo fica no toque longo / passar o mouse.

  Ideia discutida com [@antigerme](https://www.waze.com/user/editor/antigerme), que recusou duas propostas anteriores (selos que explicavam o que o editor já lia) e apontou o caminho certo: *"os editores de mapas não são assim tão burros para precisar dessa muleta"*.

---

## v2026.08.17-01

### Adicionado
- **O pedido de "duplicado" agora diz duplicado DE QUEM — e mostra onde.** Antes o card dizia só `Motivo: Duplicado`, que é meia frase: o que decide é qual é o outro local. Agora ele diz `Duplicado de “Natan Estacionamento”` e o mini-mapa ganha um marcador (losango roxo) na posição desse outro local, ao lado do marcador do local do pedido — dá pra ver num olhar se são de fato o mesmo lugar ou dois vizinhos parecidos.

  O Waze sempre mandou o dado (medindo as filas dos seis países, **os 7 pedidos de duplicado trazem o id do outro local**), mas não manda o nome dele: a busca só devolve locais que têm pedido pendente, e o local duplicado normalmente não tem. Medido: em 6 de 6 casos reais o alvo **não** estava na resposta. O app agora vai buscar o nome, e acha em 6 de 6.

  Quando não dá pra resolver — local apagado, ou fora do alcance da busca —, o card volta a dizer só `Duplicado`, sem "de" pendurado. Achado por [@antigerme](https://www.waze.com/user/editor/antigerme), que reparou que o WME mostrava o nome e o app não.

  **Correção de servidor, sem número de versão novo** (o rodapé continua `v2026.08.17-01`): na primeira versão a busca pelo outro local partia do primeiro canto do local em vez do centro dele. Em local desenhado como área isso desloca a busca — num estacionamento em Salvador, **272 metros** —, e o duplicado ficava de fora por pouco, com espaço de sobra do outro lado. Achado por [@antigerme](https://www.waze.com/user/editor/antigerme) no primeiro caso real depois do lançamento.

---

## v2026.08.16-08

### Adicionado
- **Ao ampliar uma foto, você vê de quando ela é.** A etiqueta do canto, que antes só dizia qual foto era (`3 / 7`), agora diz também a idade: `3 / 7 · há 2 meses`, ou o ano quando é antiga. A data exata aparece ao passar o mouse.

  Isso importa por causa da lixeira: a pergunta que vem antes de excluir uma foto é *"isto ainda é este lugar?"*. Medindo as filas dos seis países, **39% das fotos têm mais de três anos** — a mais antiga tinha quase doze — e até agora nada na tela dizia isso. Quase metade tem menos de um mês, então a idade separa na hora o que é proposta nova do que é acervo antigo do local.

  Não custa nenhuma consulta a mais: o dado já vinha junto com as fotos. Ideia de [@antigerme](https://www.waze.com/user/editor/antigerme).

---

## v2026.08.16-05

### Adicionado
- **Ao ampliar uma foto, você vê todas as fotos do local de uma vez.** Uma tira de miniaturas embaixo, tocáveis para pular direto — antes só dava para ir tateando no `‹ ›`, sem saber quantas faltavam nem o que vinha. A foto do pedido continua marcada com o mesmo selo (✨ nova, 🚩 denunciada) também na tira, senão seriam N fotos iguais.

  Ajuda mais em dois casos que são exatamente onde a decisão mora: **foto denunciada** (o pedido é sobre uma foto entre várias) e **foto nova** (a proposta ao lado das que o local já tem).

  Aparece só quando o local tem duas ou mais fotos — cerca de um terço dos pedidos. E **não custa dados nenhum**: o app já adianta as fotos do pedido seguinte enquanto você olha o atual, então quando você amplia elas já estão no aparelho, e a tira reaproveita exatamente as mesmas. Observação de [@antigerme](https://www.waze.com/user/editor/antigerme), que percebeu o desperdício na primeira versão.

  **A tira nunca cobre a foto.** Medi o espaço livre em cinco aparelhos: na maioria sobra bastante, mas no iPhone SE com foto em pé sobram 27 pixels e no celular deitado, nenhum. Então ela ocupa espaço de verdade em vez de flutuar por cima — a foto encolhe um pouco, mas continua inteira à vista.

---

## v2026.08.16-04

### Corrigido
- **Rodando fora do Cloudflare, o app estava com uma camada de segurança a menos.** A política que restringe quais scripts podem rodar na página existia em dois lugares: dentro do próprio HTML e num arquivo que só o Cloudflare lê. Quem subisse o app num servidor próprio ficava só com a primeira — e nada avisava. Agora o servidor próprio manda a política junto, igual ao Cloudflare, e um teste sobe o servidor de verdade para conferir que ela sai na resposta.

### Alterado
- **Uma permissão que não servia para nada saiu da política de segurança.** Ela liberava o domínio da análise de tráfego do Cloudflare, que não é carregado neste app. Permissão que não é usada é permissão que alguém reaproveita sem pensar.

---

## v2026.08.16-03

### Alterado
- **O carregamento do próximo pedido parou de atrapalhar o atual.** O app adianta as fotos do pedido seguinte enquanto você olha o de agora — bom recurso, mas ele começava no mesmo instante que a foto que você precisa ver. Num pedido com quatro fotos isso eram 189 KB do que ainda não interessa disputando banda com os 12 KB que interessam. Agora ele espera a foto atual terminar.
- **Menos uma coisa segurando o desenho da tela.** O trecho que aplica o tema antes de tudo virou parte da própria página em vez de um arquivo separado — uma requisição a menos, sem afrouxar nenhuma regra de segurança.

---

## v2026.08.16-02

### Alterado
- **A sua foto de perfil deixou de atrasar o primeiro pedido.** Ela vem do Waze com 214 KB para aparecer com 32 pixels no cabeçalho — é a imagem mais pesada do app e a menos importante, e não existe versão menor no Waze. Agora ela só começa a ser buscada **depois que o primeiro card está na tela**, e ainda espera o aparelho ficar ocioso.

  Em rede móvel esses 214 KB eram mais de um segundo de banda ocupada bem na hora em que você está esperando **ver** o pedido. O espaço dela no cabeçalho fica reservado desde o começo, então quando a foto chega nada se move.

  Se a sua fila estiver vazia, ela carrega assim mesmo — ninguém fica com o círculo cinza para sempre.

---

## v2026.08.16-01

### Alterado
- **O app abre mais rápido, principalmente no celular.** Quatro mudanças, todas medidas contra o relatório do Lighthouse que [@antigerme](https://www.waze.com/user/editor/antigerme) rodou na produção:

  - **Um arquivo de estilo em vez de dois, e agora minificado.** O nosso CSS ia para o navegador com todos os comentários — e comentário comprime, mas não some: eram 23,4 KB que viraram 5,3 KB. Como ele bloqueia o desenho da tela, essa é a maior economia da lista.
  - **As três miniaturas da tela de entrada emagreceram de 65 KB para 30 KB.** Elas tinham 240 pixels de largura e são exibidas com 72 — foram para 144, que já sobra até em tela de alta densidade. Foto não encolhe na compressão, então esses 35 KB eram desperdício puro em dado móvel.
  - **A sua foto de perfil deixou de atrapalhar.** Ela vem do Waze com 214 KB e aparece com 32 pixels no cabeçalho; não existe versão menor (testei). Agora ela é buscada com prioridade baixa e a **foto do pedido** com prioridade alta — o que você precisa ver para decidir passa na frente.
  - **Os scripts não seguram mais o desenho da página.**

  Nada disso muda o que o app faz, nem adiciona qualquer consulta ao servidor.

---

## v2026.08.15-03

### Alterado
- **O modo treino agora usa 30 pedidos seus de verdade, escolhidos para serem diferentes entre si.** Antes eram um exemplo inventado e três pedidos reais — os três primeiros da fila. O problema é que a fila vem ordenada por data, não por variedade: na fila do [@antigerme](https://www.waze.com/user/editor/antigerme) os três primeiros são **do mesmo tipo**, então o treino mostrava um tipo de pedido só, de dez que existiam.

  Agora o treino monta a lista em rodízio — um de cada tipo, depois o segundo de cada, e assim por diante. Medido nas filas reais de Brasil, França, Reino Unido, México, Espanha e Portugal: pegando 30 na ordem da fila, você veria de 5 a 8 dos tipos existentes; **por variedade, você vê todos, nos seis países**. E como a variedade fica na frente, quem sai no quinto card já viu cinco tipos diferentes.

  O 30 é o tamanho de uma página do WME, para ser a mesma unidade que você já conhece.

  **Os exemplos inventados continuam existindo, mas só como piso.** Se a sua fila estiver vazia ou muito curta — o que é comum no primeiro minuto, antes de ela terminar de carregar —, o treino completa com eles. Ninguém fica sem treino por estar com a fila limpa. Ideia de [@antigerme](https://www.waze.com/user/editor/antigerme).

### Corrigido
- **No treino, o "Restam" mostrava um número menor que a quantidade de cards.** Ele estava fixo em 3 enquanto o treino montava 4 cards, então o contador chegava a zero com um card ainda na tela. Agora sai da própria lista do treino.

---

## v2026.08.15-02

### Adicionado
- **O app avisa quando a sua sessão está para vencer.** Uma linha discreta embaixo do placar, nos últimos dias: *"Sua sessão vence em 3 dias · renove num computador"*. Ela existe porque o fim da sessão sempre chegava de surpresa, e chegava no pior lugar — no celular, onde não há como renovar: quem entrou pelo QR precisa de um computador, e descobrir isso no meio da fila custa a triagem inteira.

  **O prazo é real, medido, não estimado.** O Waze troca o seu cookie de sessão a cada resposta, mas o vencimento não muda junto: em três consultas seguidas o cookie veio diferente nas três e a data de validade ficou parada. É essa data que o app mostra. Se você entrar de novo no editor do Waze, o prazo novo chega na próxima busca e o aviso some sozinho.

  Não é botão nem link, de propósito: nesse tamanho de texto o alvo ficaria menor que o mínimo tocável, logo acima da área onde você desliza o card. E some no "Sair", como todo o resto. Ideia de [@antigerme](https://www.waze.com/user/editor/antigerme).

---

## v2026.08.15-01

### Adicionado
- **O ícone do app instalado ganha um pontinho quando há pedidos esperando — no computador.** Sem número, de propósito: o ponto só pode ser escrito enquanto o app está aberto, então um "118" ficaria congelado no ícone e mentiria a partir do instante em que você fecha. O ponto diz apenas *"tem trabalho"*, e isso continua verdade. Some sozinho quando a fila zera e quando você sai.

  **Onde ele aparece de verdade** (esta parte foi corrigida depois da entrega, quando [@antigerme](https://www.waze.com/user/editor/antigerme) testou no aparelho dele e não viu ponto nenhum):

  | onde | aparece? |
  |---|---|
  | Windows, macOS e ChromeOS, app instalado pelo Chrome ou Edge | sim |
  | **Android** | **não, e não é possível** |
  | iPhone e iPad, app na tela de início | só com notificações autorizadas |

  **No Android o pontinho nunca vai aparecer**, e não é falta do app nem instalação errada: o Chrome do Android não tem essa função. O badge do Android é derivado de notificação e o sistema só deixa *esconder* um, nunca acender — por isso a função nunca foi portada para lá. Trocar o ponto por um número também não resolveria: o número é justamente a parte que o Android não sabe fazer.

  **Não pede permissão de notificação nenhuma.** No iPhone o pontinho depende de notificações autorizadas; se não estiverem, ele simplesmente não aparece — e o app não te interrompe pra pedir. Onde a função não existe, o app não faz nada e não reclama: o "Restam" na tela continua sendo o indicador que funciona em todo aparelho. Ideia de [@antigerme](https://www.waze.com/user/editor/antigerme).

---

## v2026.08.14-01

### Corrigido
- **O botão de atualizar quebrava com "Erro inesperado".** Clicar em atualizar — ou aplicar um filtro — falhava com `semAnimar is not defined` e a fila não recarregava. Relatado por [@antigerme](https://www.waze.com/user/editor/antigerme), com print. Entrou na versão anterior e ficou algumas horas no ar. Corrigido.

---

## v2026.08.13-05

### Alterado
- **O modo treino agora usa os seus pedidos de verdade.** Antes eram três exemplos inventados, que ensinavam o gesto mas não o que é difícil: olhar uma foto borrada, um nome ruim, um endereço errado e **decidir**. Agora vem um exemplo controlado primeiro — pro primeiro toque não ter surpresa — e depois os seus próprios pedidos, com foto, mapa e mudanças propostas.

  Nada continua sendo enviado, e agora dá pra **ver** isso: os pedidos que você tratou no treino continuam na fila quando você sai. Ideia de [@antigerme](https://www.waze.com/user/editor/antigerme).

### Corrigido
- **As ações de foto não eram bloqueadas no modo treino.** Aprovar e excluir foto ficavam de fora da trava — o que não fazia diferença enquanto os exemplos não tinham foto, mas passaria a apagar foto do mapa de verdade agora que o treino usa pedidos reais. Bloqueadas, e os dois botões somem no treino. Marcar em lote também.

---

## v2026.08.13-04

### Corrigido
- **No Galaxy Fold, a faixa do modo treino empurrava os botões do card para fora da tela.** Ela ficou mais baixa em aparelhos de tela curta, e os três botões voltaram a caber.

  Ficava registrado aqui que, no celular deitado e no iPhone SE de 2016, os dois botões maiores passavam da borda por 2 a 4 pixels — algo que **já acontecia antes do modo treino existir**, também na fila normal.

  **Isso não acontece mais** (verificado em 2026-08-16). Medido em quatro aparelhos, com e sem foto, com e sem a faixa do treino: nenhum botão passa da borda, e sobram entre 15 e 17 pixels em todos. Não dá para apontar qual mudança resolveu — o layout do card foi reescrito várias vezes desde então —, então fica só o registro de que o defeito não existe mais, para ninguém procurá-lo de novo.

---

## v2026.08.13-03

### Corrigido
- **A faixa do modo treino ficava escrita por cima do placar.** Os dois textos ocupavam o mesmo espaço e se sobrepunham. Relatado por [@antigerme](https://www.waze.com/user/editor/antigerme), com print do celular. Agora a faixa fica acima do placar, ocupando espaço próprio.

- **O placar contava de trás pra frente ao entrar no treino.** Ele animava dos seus números reais até os do treino, o que dá a impressão de que o seu trabalho mudou — mudou só o placar que você está olhando. Agora ele troca na hora.

- **A tela ficava vazia por dois segundos ao terminar o treino.** O último aviso aparecia flutuando sobre uma área em branco. Agora ele vem dentro da própria tela de "Treino concluído", que abre na hora.

## v2026.08.13-02

### Adicionado
- **Modo treino: dá pra praticar sem enviar nada ao Waze.** Três pedidos de exemplo onde você rejeita, pula e marca como lido à vontade — e a cada ação o app diz o que *teria* acontecido de verdade. Nada sai daqui. Entra pela **Ajuda › "Praticar sem enviar nada"** ou pelo botão "Quero treinar antes" no aviso de primeira vez, e a sua fila real volta intacta ao sair.

  Ele existe porque duas das três ações escrevem no Waze **em seu nome**, e a rejeição não tem volta depois dos segundos do Desfazer. Poder errar de mentira vale mais que qualquer texto explicativo.

- **O app passou a dizer o que cada ação FAZ, não só o que ela quer dizer.** Na primeira vez que você rejeita e na primeira vez que marca como lido, aparece uma linha explicando o efeito real. A diferença importa mais no ✓: **marcar como lido não aprova nada** — o pedido continua existindo, só sai da sua fila. O ✓ verde sugere o contrário para quem chegou agora.

## v2026.08.13-01

### Adicionado
- **Um aviso "Como funciona" no primeiro card.** Os três botões (✕ ↑ ✓) só tinham nome para leitor de tela e para quem passa o mouse — e passar o mouse não existe no celular. Quem nunca usou via três círculos coloridos e adivinhava. Agora, no primeiro pedido da primeira vez, aparece uma explicação curta do que cada um faz. Uma vez só; depois disso, ela fica na **Ajuda › "Ver de novo Como funciona"**.

  A alternativa era escrever o nome embaixo de cada botão — e ela foi medida e recusada: custaria 20px de **foto** em todo card, para sempre, para ensinar algo que se aprende uma vez.

- **"Já instalei — entrar", na opção de login automático.** Quem instalava a extensão com a página aberta ficava esperando para sempre: o app pergunta à extensão uma única vez, no carregamento, e a extensão não entra numa aba que já estava aberta. O botão aparece depois que você clica em instalar e recarrega a página, que é o que faz a ligação funcionar. O app também volta a perguntar sozinho quando você retorna para a aba.

## v2026.08.12-02

### Adicionado
- **A tela de entrada agora diz quem pode entrar, antes de você tentar.** Até aqui só se descobria depois de instalar a extensão, entrar no WME e voltar — e a recusa dizia apenas "certos níveis de editor". Agora o critério está escrito logo de cara: **editor nível 3 ou acima que seja Area Manager, ou staff do Waze**. O modal de recusa passou a dizer o mesmo, em vez da frase vaga.

- **O app se mostra antes de pedir qualquer coisa.** Três telas de exemplo — um pedido com foto, o mapa e as mudanças propostas — logo abaixo das opções de entrada. Quem chega novo estava sendo convidado a instalar uma extensão sem nunca ter visto do que se trata.

### Alterado
- **A frase de boas-vindas parou de pedir a coisa errada.** Ela dizia *"você precisa fornecer seus cookies de autenticação"* — que não é verdade em dois dos três caminhos (pela extensão e pelo código você não fornece cookie nenhum), e que assusta quem não é técnico. Agora diz o que o app faz: *"Triagem rápida dos pedidos de places que chegam no Waze: você vê um por vez e decide com um toque."*

  No celular, a faixa de "quem pode entrar" fica **abaixo** dos botões, e no computador acima. Não é capricho: em cima, ela empurrava o botão principal para fora da primeira tela no Galaxy Fold e no iPhone SE. Medido antes e depois, em seis aparelhos — o botão principal continua exatamente onde estava.

## v2026.08.12-01

### Adicionado
- **No iPhone e no iPad, a tela de abertura agora tem versão clara e versão escura**, e o aparelho escolhe pela sua preferência. É o que faltava do relato de [@antigerme](https://www.waze.com/user/editor/antigerme) sobre o clarão branco na abertura.

  No Android a limitação continua: o fundo da abertura vem de um arquivo que o navegador lê uma vez e que **não** aceita duas cores. No iPhone existe um caminho diferente, que aceita — e é ele que está sendo usado agora, em 17 tamanhos de tela, do iPhone SE ao 16 Pro Max, mais os iPads.

- **As imagens que aparecem na hora de instalar o app foram refeitas.** Eram duas, antigas. Agora são seis, tiradas da fila de verdade: o card com foto, um pedido de foto nova com as fotos que o local já tem, o mapa de evidência, as mudanças propostas em antes/depois, a tela de filtros e o app no computador.

  Estão em inglês porque os testadores são de vários países e essas imagens **não** podem variar por idioma — quem escolhe a língua do resto do manifesto (nome, descrição, atalhos) não cobre as imagens. O nome de quem enviou cada pedido foi trocado por um genérico: são imagens públicas.

## v2026.08.11-01

### Corrigido
- **A tela de abertura não seguia mais o seu tema.** Quem usa o app instalado no celular em modo escuro via um clarão branco por meio segundo antes do app aparecer. Relatado por [@antigerme](https://www.waze.com/user/editor/antigerme), com vídeo e print do aparelho.

  A **barra de status** agora acompanha a sua preferência desde o primeiro instante — antes ela vinha num azul aceso fixo, que era metade do clarão. E o fundo da abertura passou a ser o mesmo do tema escuro do app, em vez de branco.

  Uma ressalva honesta: o fundo dessa tela é definido num arquivo que o navegador lê **uma vez**, e ele **não aceita** duas cores por preferência — é limitação da plataforma, não escolha nossa. Enquanto isso não mudar, ele é único. Quem usa o tema claro pode ver a abertura escura por um instante; é o inverso do problema relatado, e menor.

## v2026.08.07-03

### Corrigido
- **Os botões de aprovar e excluir foto ficavam ativos durante o Desfazer.** No card, os ✕/↑/✓ ficam apagados e sem resposta enquanto a janela corre; no lightbox eles continuavam com cara de clicáveis. Agora seguem a mesma regra — e é a **mesma função** que trava os dois, para não voltarem a divergir. Relatado por [@antigerme](https://www.waze.com/user/editor/antigerme).

- **"Conexão instável" que não passava, e só o "Sair" resolvia.** Depois do deploy anterior — que invalidou as sessões existentes de propósito —, quem tinha sessão antiga via esse aviso a cada tentativa e ficava preso: o app achava que a sessão continuava válida e nunca oferecia a tela de entrar. Relatado por [@antigerme](https://www.waze.com/user/editor/antigerme).

  A causa não era a criptografia: o app decidia "sessão viva" pela **ausência** de um sinal de erro, e a resposta que diz "sua sessão não existe mais" não trazia esse sinal. Agora ela traz, e o app só considera a sessão viva quando a verificação **responde de verdade**. Oscilação de rede continua não derrubando ninguém — que era o defeito oposto, corrigido antes.

## v2026.08.07-01

### Corrigido
- **Na VM, a limpeza automática apagava as sessões boas.** Quem rodasse o app fora da Cloudflare via todo mundo ser deslogado a cada boot do servidor e a cada hora. A rotina que remove sessões abandonadas usava o mesmo critério para dois tipos de registro que guardam datas com significados opostos — a do pareamento é "vence em", a da sessão é "usada pela última vez em" —, e por isso julgava tudo como vencido. Não afetava quem usa a versão hospedada.

## v2026.08.06-07

### Melhorado
- **O que está guardado no servidor não abre sem o seu aparelho.** Antes, a chave que decifra os seus cookies era um segredo do servidor: quem tivesse esse segredo e uma cópia do banco lia tudo. Agora a chave é derivada do **token de sessão que fica no seu aparelho** — o servidor sozinho não decifra nada. Um vazamento do banco, um acesso indevido ou um pedido judicial devolvem blocos embaralhados que não servem para nada.

  Isso **não** protege contra quem publica código novo no servidor: essa pessoa pode registrar o seu token quando ele chega. A diferença é o alcance — deixa de ser "todos os editores, inclusive os de ontem" e passa a ser "quem usar o app enquanto esse código estiver no ar". A Ajuda foi atualizada para dizer exatamente isso, sem promessa a mais.

- **Sessão que não abre mais é apagada na hora.** As sessões criadas antes desta mudança não funcionam mais (você entra de novo, uma vez). Antes elas ficavam guardadas até vencer, ainda legíveis pelo servidor — o oposto do que a mudança acima promete. Agora, na primeira tentativa de uso, o registro é removido.

- **O QR do pareamento parou de vazar o segredo no endereço.** O link virava `.../?pair=CÓDIGO`, e endereço fica registrado no servidor — ou seja, a chave ia parar no log ao lado do dado que ela protege. Agora vai depois do `#`, que o navegador **não** envia. Links antigos continuam funcionando.

- **O código de 6 caracteres agora aparece só quando você pede.** No "Conectar outro aparelho" existe um botão **"Sem câmera? Mostrar um código"**. O motivo não é de tela: o segredo do QR tem 20 caracteres e o digitado tem 6, e é dele que sai a chave do pareamento. Se o curto existisse sempre, um vazamento traria a versão fraca ao lado da forte. Criado só sob demanda, ele existe por 5 minutos, para quem realmente não tem câmera.

  Quem entra pelo código **não fica com nada mais fraco**: no fim do pareamento os dois caminhos criam a mesma sessão, com a mesma proteção.

## v2026.08.06-06

### Melhorado
- **Aprovar virou um botão só, do tamanho da lixeira, e os dois ganharam cor.** Saiu a barra preta com o texto "esta foto ainda não está no mapa": o ✨ em cima da foto já dizia isso, e a barra custava 78px de foto — num app cujo produto é a foto, é o troco errado. No lugar, um **✓ verde** no mesmo canto onde mora a **🗑 vermelha**, do mesmo tamanho. Nunca aparecem juntos: foto pendente se aprova, foto que já está no mapa se exclui.

  A cor não é só enfeite — **conserta um problema de leitura que já estava no ar**. Os botões eram um preto transparente, então a foto atravessava e num fundo claro o ícone branco quase sumia (2,85:1, abaixo do mínimo de 3:1 das normas de acessibilidade). Com a cor cheia o número não depende mais da foto: 4,83:1 no vermelho e 5,48:1 no verde. Cada botão ganhou também uma borda de dois tons, clara por dentro e escura por fora, pra não desaparecer sobre uma foto da mesma cor dele.

  E a dica "toque duplo amplia…" parou de ficar **cortada** pelo botão em tela estreita. Sugerido por [@antigerme](https://www.waze.com/user/editor/antigerme).

### Corrigido
- **Excluir logo depois de aprovar podia deixar a foto no mapa.** Se você aprovasse uma foto e mandasse excluí-la antes de a janela do Desfazer fechar, as duas ordens cruzavam e a foto acabava ficando — o contrário do que você pediu. Agora a aprovação é sempre enviada antes da exclusão.

## v2026.08.06-05

### Adicionado
- **Dá para aprovar uma foto nova sem sair do app.** Abra a foto do pedido e, se ela ainda não está no mapa, aparece **"Aprovar"** embaixo. Tocou, ela entra — o ✨ some na hora e o botão vira lixeira, porque a partir dali a foto está no mapa como qualquer outra. Pedido de um global champ, trazido pelo [@antigerme](https://www.waze.com/user/editor/antigerme).

  Vale **só para foto**, e o motivo é o que a decisão exige de você: uma foto ou serve ou não serve, e ela está inteira na sua tela. Nome, categoria, endereço e posição continuam sem "aprovar" no app — ali aprovar é escolher um valor, e quem tem campo para isso é o WME (o botão ↗ do card).

  Aparece para quem já podia excluir foto: **nível 6 com Area Manager**, ou staff do Waze. E é preciso ter **ampliado** a foto — não há atalho pelo card, justamente porque aprovar sem olhar não é aprovar.

  O **Desfazer** funciona igual ao do swipe: a foto só é enviada ao Waze quando a janela fecha sozinha, então dá tempo de voltar atrás. Quem desligou o Desfazer nas Preferências continua sem banner, e o envio sai na hora com o botão virando indicador de progresso. Aprovar **não conta no placar** — o placar é do que você triou, e a foto é uma decisão dentro do pedido.

## v2026.08.06-04

### Melhorado
- **Excluir foto agora é um toque só.** Acabou a pergunta "excluir esta foto?": tocou na lixeira, a foto sai. Você já abriu a foto, navegou até ela e mirou num alvo pequeno — perguntar de novo era desconfiar de você.

  No lugar entra o **Desfazer** que o app já usa no swipe: a foto some na hora e você tem alguns segundos para se arrepender. Ele **respeita a sua preferência** — quem desligou o Desfazer nas Preferências não vê banner nenhum e a exclusão vai direto, com a lixeira virando um indicador de progresso enquanto o Waze responde.

  E some o aviso "Foto excluída": a foto sumindo já é a confirmação. Ficam só os avisos que a tela não mostra sozinha — "outro editor já tinha excluído" e os erros.

## v2026.08.06-03

### Melhorado
- **Excluir foto ficou bem mais rápido e deixou de parecer travado.** Antes, ao confirmar, o diálogo fechava na hora e por alguns segundos nada indicava que o app estava trabalhando — parecia que tinha engasgado. Agora o diálogo fica com **"Excluindo…"** até o Waze responder, e só então fecha.

  E a espera encolheu de verdade: o app deixou de perguntar ao Waze quem é você a cada exclusão, e passou a **adiantar** a consulta ao local no instante em que você toca na lixeira — enquanto você lê a pergunta. Medido: o tempo depois do "Excluir" caiu de **727 ms para 3 ms**. Relatado por [@antigerme](https://www.waze.com/user/editor/antigerme).

## v2026.08.06-01

### Melhorado
- **O próximo pedido já vem pronto.** O app carrega o pedido seguinte **por inteiro** enquanto você olha o atual — foto, as outras fotos e o mapinha. Quando você passa o card, ele já está lá: sem caixa cinza esperando carregar.

  E dos **dois pedidos depois desse** ele adianta a primeira imagem. Assim, se você parar um pouco num pedido e depois passar três rápido, os três já têm imagem. **Isso não consome dados a mais** — eles seriam baixados de qualquer jeito quando chegassem na sua vez; o app só aproveita o tempo em que a conexão estaria parada.

  **Sem pesar nos seus dados**: esse carregamento antecipado tem prioridade baixa, então nunca atrasa o que está na sua tela agora; respeita o modo de economia de dados do aparelho; e para nas 4 primeiras fotos de cada pedido — as demais chegam quando você navegar até elas.

## v2026.08.05-04

### Interno
- **Ordem de carregamento do CSS invertida.** Mudança de bastidor, sem efeito visível: medido pixel a pixel em 150 telas (25 estados × 3 aparelhos × claro e escuro), **zero diferença**. Serve pra que ajustes de estilo do app parem de ser silenciosamente ignorados pelo framework — uma fonte recorrente de "arrumei e não pegou".

### Corrigido
- **Botão ✕ ficava quadrado ao receber foco.** O anel de foco sobrescrevia o formato do próprio botão. Aparecia ao abrir Filtros, Ajuda, a foto ampliada e o mapa ampliado pelo teclado.

## v2026.08.05-03

### Corrigido
- **Faixa vazia atravessando o mapa.** No celular, o mapa aparecia cortado por uma tira em branco, com o mapa continuando do outro lado — como se os pedaços não se encaixassem. Encaixam agora, no mapa do card e no ampliado. Relatado por [@antigerme](https://www.waze.com/user/editor/antigerme) com print do aparelho.

## v2026.08.05-02

### Adicionado
- **Lixeira na foto ampliada.** Abriu a foto e é lixo? Toca na lixeira, no canto de baixo, e ela sai do local. Pergunta uma vez antes — é a única ação do app que muda o mapa em si, e não tem desfazer.

  Aparece só para **editores nível 6 que são gerentes de área**, e só na foto que já está no mapa: a foto **proposta no pedido** (a do ✨) continua saindo pelo ✕ ou ✓ do card, que é o caminho dela.

  Antes de excluir, o app **relê as fotos do local no Waze**. O motivo é que o Waze não aceita "apague esta foto" — só "a lista de fotos agora é esta". Sem reler, excluir uma foto lixo apagaria junto qualquer foto que outro editor tivesse subido nesse meio-tempo, sem aviso nenhum.

## v2026.08.05-01

### Adicionado
- **Toque no mapa para ampliar.** Pedido dos testadores: agora dá para tocar no mapa do card e abrir em tela cheia, arrastando e dando zoom para ver o entorno — pinça, roda do mouse, duplo toque, e botões de + / − para quem prefere. Um botão volta ao enquadramento do pedido quando você se perder.

  **É mapa de verdade, não a mesma imagem esticada**: arrastar busca as áreas novas conforme você navega. Fecha pelo ✕, pelo Esc e pelo voltar do aparelho, como a foto ampliada.

## v2026.08.04-11

### Interno
- **O mapa passou a ser testado contra a queda do servidor de blocos do Waze.** Eles vêm de fora e não estão sob nosso controle; se um dia mudarem de endereço ou bloquearem, o card continua mostrando os marcadores, a linha do movimento e a escala — você perde o desenho das ruas, mas não a informação que o texto sozinho não dá.

## v2026.08.04-10

### Corrigido
- **O card seguinte agora chega pronto quando ele abre no mapa.** O app já adiantava a foto do próximo pedido, mas em **1 de cada 4** o primeiro slide é o mapa — e em **1 de cada 5** não há foto nenhuma, então não adiantava nada e você via a caixa cinza esperando. Agora ela adianta o que o próximo card vai mostrar de fato.

  Não gasta mais dados: os blocos do mapa seriam baixados de qualquer jeito quando o card chegasse. A fila é sequencial, então o "próximo" é literalmente o próximo que você vê.

## v2026.08.04-09

### Alterado
- **A foto de um local novo agora se identifica como proposta.** Quem usa leitor de tela ouve "Foto proposta junto com o local novo…", e quem passa o mouse lê a mesma coisa. Antes ela era descrita como uma foto qualquer.

  **Sem selo ✨ de propósito**: num local novo *todas* as fotos são novas — não existe local novo com foto que já esteja no mapa. O selo apareceria em todos esses cards e deixaria de significar algo justamente onde ele decide: no pedido de foto, onde aponta *uma* entre várias.

## v2026.08.04-07

### Corrigido
- **O mapa gasta menos dados no celular deitado.** Em tela deitada a área do mapa é mais larga que um bloco do mapa do Waze, e o app acabava baixando até **6 blocos** por card em vez de 2. Agora são **2,27 em média** (era 3,24), com o mesmo enquadramento. Em pé a economia também apareceu: 1,29 por card, contra 1,94.

### Interno
- Mais medição saiu da bancada e entrou no teste automático: o mapa agora é verificado contra os **51 pedidos reais de 6 países** (enquadramento, orçamento de blocos, zoom coerente, região), os **três formatos de foto** (paisagem, quadrada e retrato) e o **contraste do texto do mapa** nos 4 idiomas. Foi esse teste que achou o gasto extra em tela deitada.

## v2026.08.04-06

### Corrigido
- **A proporção da foto não decide mais o layout do card.** Foto de retrato — que é como celular fotografa — espremia o texto e fazia o card rolar por dentro, e quando isso acontece **arrastar pra cima rola em vez de pular**: o gesto morre.

  Medido com 51 pedidos reais de 6 países num celular dobrável:

  | foto | cards que não cabiam |
  |---|---|
  | paisagem 800×400 | 0 de 51 |
  | quadrada 512×512 | 20 de 51 |
  | retrato 1080×1920 | **31 de 51** |

  Valia para todo tipo de pedido e todo país. Passava despercebido porque o teste automático usava uma foto 800×400 — o único formato que nunca falha.

### Alterado
- **O teste automático passou a usar pedidos reais de seis países** (Brasil, França, Reino Unido, México, Espanha e Portugal) em vez de sete cards escritos à mão, todos brasileiros. Agora todo envio de código renderiza endereço britânico, nome francês e tipos de pedido que a fila brasileira não tem.

## v2026.08.04-05

### Adicionado
- **Mini-mapa em todos os cards.** Ele entra como mais um slide do carrossel da foto — dá pra ir e voltar entre a foto e o mapa nas setas ‹ ›. Não ocupa espaço a mais: quando o pedido não tem foto, o mapa toma o lugar do "Sem Imagem".

  Ele mostra **onde o pedido acontece**, com o mapa do próprio Waze: parques em verde, água em azul, prédios e os pontos conhecidos da vizinhança. Quando o pedido move o local, aparecem os dois pontos — **antes** em cinza e **depois** em verde — ligados por uma linha, com barra de escala. Pontos de entrada aparecem como quadradinhos: verde o que entra, vermelho o que sai.

  Isso resolve o que era impossível decidir olhando: `moveu 36 m` é exato e não diz nada — 36 metros pode ser acertar a porta ou jogar o local dentro do rio.

- **Aviso quando a posição proposta não cabe no mapa.** Existe de verdade: na fila de teste há pedidos propondo mover um local **82 km**. Antes o mapa mostraria um ponto só, calado. Agora avisa em vermelho, e a decisão é imediata.

### Alterado
- **Ponto de entrada agora mostra a DISTÂNCIA, não a coordenada.** Era `+ entrada -23.50382, -46.84458`; agora é `+ Entrada Av. José Salomé · entrada a 4 m do local`. A mediana real é 29 m — mas apareceram pedidos propondo entrada a **16 e 82 km** do próprio local, que em coordenada passavam batido.

## v2026.08.04-04

### Alterado
- **"Atualização de detalhes" e "Local marcado" seguem desmarcados por padrão** — agora por escolha de produto, não por limitação. O app é estilo Tinder: o ritmo do swipe funciona quando há o que **olhar**, e esses dois tipos costumam ser texto. Na fila de teste, os 5 tipos do padrão somam 178 cards com **66% de foto**; os dois de fora, 117 cards com **44%**.

  Eles continuam no filtro, com o mesmo nome do WME, a um toque de distância — e agora **cabem na tela**, o que antes não acontecia. Se você trabalha bastante esses pedidos, é só marcar uma vez: sua escolha fica salva.

## v2026.08.04-03

### Corrigido
- **Os cards de "Atualização de detalhes" e "Local marcado" voltaram a caber na tela**, e por isso voltam a vir **marcados** no filtro. Em celular dobrável e em tela deitada eles passavam a rolar por dentro — e quando isso acontece, arrastar pra cima *rola* em vez de *pular*, ou seja, o gesto morre. Medido em 117 pedidos reais desses dois tipos, em 4 aparelhos × 4 idiomas: **156 casos com problema viraram zero.**

### Alterado
- **Categoria e Endereço agora seguem o mesmo desenho de Tipo, Criador e Marca**: `RÓTULO: valor` numa linha. Eram as únicas duas linhas com ícone e rótulo empilhado — duas maneiras de mostrar a mesma coisa no mesmo card. Além de ficar mais consistente, **sobra mais espaço pra foto**: até +95px em celular comum, +47px no dobrável.
- **O motivo do reporte saiu de dentro da caixa rosa.** Em 15 de cada 17 reportes o usuário não escreve comentário nenhum — e a caixa existe pra segurar esse texto. Sem ele, sobrava só a moldura ocupando espaço. O motivo continua em destaque; a caixa agora só aparece quando há de fato o que ler.

## v2026.08.04-02

### Alterado
- **"Atualização de detalhes" e "Local marcado" agora vêm DESMARCADOS.** Esses dois pedidos às vezes chegam carregados de informação — diff longo, lista grande, comentário comprido — e o card deles ainda não cabe em tela pequena nesses casos. Enquanto isso não for acertado com calma, eles ficam de fora por padrão.

  **Continuam no filtro**, com o mesmo nome do WME e a um toque de distância: é só marcar em *Filtros* para vê-los. Quem já tinha marcado alguma coisa mantém a própria escolha — o padrão só vale para quem está começando.

## v2026.08.04-01

### Alterado
- **O filtro de tipos agora tem as mesmas 7 opções do WME.** Antes eram 3, e a terceira — "Reportes/Atualizações" — juntava coisas bem diferentes num balaio só. Agora dá pra separar:

  | antes | agora |
  |---|---|
  | Novos Locais | **Novo local** |
  | Novas Fotos | **Nova foto** |
  | Reportes/Atualizações | **Atualização de detalhes** · **Local marcado** · **Excluir local** · **Foto sinalizada** · **Excluir foto** |

  Na fila de teste isso separou 48 atualizações de detalhes, 17 locais marcados e 3 pedidos de exclusão que antes vinham misturados. Quem quer passar só nos reportes de local fechado/duplicado agora consegue.

  Os nomes são os **mesmos do WME**, nos 4 idiomas — se você conferir pelo ↗, vai ler a mesma palavra nos dois lugares. A ordem na tela é por assunto (local primeiro, foto depois), que é diferente da do WME: lá é alfabética pelo nome técnico, o que em português coloca "Excluir foto" antes de "Novo local".

## v2026.08.02-01

### Adicionado
- **O selo de origem passou a cobrir as quatro formas de enviar um pedido**, não só duas. Além de "pelo app" e "pelo site", agora existem **"pela ajuda"** (o pedido veio pelo formulário de Ajuda e comentários) e **"por voz"** (Assistente do Mapa, o alerta falado dentro do app). Antes esses dois apareciam em inglês, com o nome técnico do Waze. Passar o mouse (ou tocar e segurar) mostra a explicação completa, com a mesma redação que você lê no WME.

### Corrigido
- **Pedido com origem "não especificada" não desenha mais um selo vazio de sentido.** O próprio WME não mostra nada nesse caso; agora o app faz igual.

### Sobre "sumiu o selo de origem"
Se você reparou que "pelo app" e "pelo site" aparecem menos do que antes, **não é defeito**: o Waze só informa a origem nos pedidos de **alteração** de um local que já existe. Local novo e foto nova nunca vêm com essa informação — e a proporção de cada tipo na sua fila muda sozinha conforme o que os usuários enviam.

## v2026.08.01-06

### Adicionado
- **No computador, a seta para baixo fecha a foto ampliada.** No celular você já fechava arrastando pra baixo; quem aprendeu o gesto ali e sentou no laptop ia direto no ↓ e não acontecia nada. O Esc continua funcionando e continua sendo o caminho principal — a seta é atalho a mais, não substituto. Só para baixo, que é o único sentido que o arraste do toque tem.

## v2026.08.01-05

### Adicionado
- **Os serviços do local agora aparecem no seu idioma.** Antes saíam com o nome técnico: `AIR_CONDITIONING`, `PARKING_FOR_CUSTOMERS`. Agora: "Ambiente climatizado", "Estacionamento para clientes". São 23 serviços, nos 4 idiomas, com a redação do próprio Waze.

### Alterado
- **Os motivos de reporte passaram a usar a redação oficial do Waze nos 4 idiomas.** Eu havia traduzido alguns por conta e errei o sentido de um: `MOVED` era "mudança de endereço" em inglês, espanhol e francês, quando o Waze diz "o local se mudou" — coisas diferentes. Curiosamente, em português o Waze usa "Mudança de endereço" mesmo: as traduções dele não são literais entre si, então cada idioma agora usa a sua.

**A categoria continua saindo como o Waze a nomeia** — a decisão anterior não mudou. Serviço é comodidade genérica (ar-condicionado é ar-condicionado em qualquer lugar); categoria o Waze regionaliza por país, e o mesmo idioma diverge entre eles.

## v2026.08.01-04

### Corrigido
- **Um motivo de reporte estava com o sentido invertido.** `DOES_NOT_MATCH_SEARCH` aparecia como "Não aparece na busca", quando o Waze quer dizer o contrário: o local **apareceu** numa busca à qual ele não corresponde. A diferença muda o que o editor faz — na leitura errada a saída seria *adicionar* nome alternativo; na certa, é revisar um nome ou apelido genérico demais. Agora: **"Não corresponde à busca"**.
- **"Fechado permanentemente" virou "Local fechado".** O Waze não diz "permanentemente", e um local pode estar fechado temporariamente.

### Adicionado
- **Mais seis motivos de reporte ganharam tradução**: duplicado, baixa qualidade, mudança de endereço, outro, residencial (casa) e sem relação. Antes apareciam com o nome técnico em inglês. A lista completa e a redação vieram do próprio editor de mapas do Waze, então é a mesma palavra que você vê ao conferir pelo ↗ do card.
- **Em telas estreitas, o motivo do reporte ficou mais compacto** para caber numa linha. Em francês, "Résidentiel (domicile)" quebrava em duas e fazia o card inteiro rolar — o que atrapalha o gesto de pular.

## v2026.08.01-01

### Alterado
- **Quando a sessão cair de verdade, o app agora diz de qual lado falhou.** Antes era sempre a mesma frase. Agora: *"O Waze recusou o acesso: seus cookies mudaram ou expiraram"* quando o problema veio de lá, e *"Sua sessão no app venceu por inatividade"* quando foi daqui. A ação é a mesma — entrar de novo — mas na próxima vez que acontecer dá pra saber a origem sem investigação.

### Corrigido
- **A causa raiz da sessão que expirava sozinha: o Waze troca o cookie a cada resposta e o app jogava fora.** Medido com cookies reais — três chamadas devolveram três valores diferentes. O app guardava o retrato do login e nunca mais o atualizava, então o retrato azedava sozinho, por mais válido que o seu acesso ao Waze estivesse. Agora o app acompanha a troca: enquanto o seu acesso ao Waze valer, a sessão vale junto.

### Removido
- **Todo o código de compatibilidade com versões antigas.** O app está em testes e o owner avisou a turma que vai precisar reinstalar. Saíram: a migração de token do armazenamento de sessão, a tolerância a endereços terminados em `.php` (herança do backend anterior), o formato de sessão sem carimbo de data e a soma retroativa do histórico. **Quem já usava precisa entrar de novo.**

## v2026.07.31-01

### Corrigido
- **A sessão expirava sozinha, sem você ter pedido pra sair.** Eram dois problemas somados.
  - **O prazo contava do login, não do último uso.** Na hospedagem atual o prazo de 21 dias era gravado uma vez e nunca renovado: quem usava o app todo dia era deslogado no dia 21 do mesmo jeito. Agora cada uso renova — enquanto você aparecer pelo menos uma vez a cada 21 dias, a sessão não vence. Quem some por mais que isso continua precisando entrar de novo, como sempre.
  - **Uma única resposta de recusa derrubava a sessão na hora.** E "recusa" não quer dizer só "seus cookies venceram": o Waze também responde assim quando recebe várias chamadas juntas, e o app faz três ao abrir. Agora, antes de derrubar, ela confirma com uma segunda chamada — se a sessão estiver viva, nada é apagado e você só vê um aviso discreto de conexão instável.
- **Dois avisos de "Sessão expirou" apareciam empilhados.** Cada chamada que falhava avisava por conta própria. Agora é uma verificação só, e um aviso só.

## v2026.07.30-14

### Corrigido
- **Um item de lista vazio aparecia como um `+` sozinho, sem nada do lado.** Acontece quando o pedido propõe adicionar um serviço em branco — o Waze manda isso mesmo. Lido na tela parecia app quebrado; agora aparece `+ (vazio)`, que é o que de fato está sendo pedido.

## v2026.07.30-13

### Corrigido
- **A categoria voltava convertida na lista de mudanças.** Ela já aparecia como o Waze a nomeia no topo do card, mas na caixa "Mudanças propostas" ainda saía como `Natural features` — o mesmo `NATURAL_FEATURES` com dois nomes na mesma tela. A conversão saiu de vez: onde o Waze regionaliza, quem manda é o Waze.
- **Nome alternativo perdia as maiúsculas.** "Escola Estadual Leovegildo de Melo" aparecia como "Escola estadual leovegildo de melo" — a mesma conversão sendo aplicada a um nome próprio, que não é código nenhum.
- **O identificador do Google deixava de ser o identificador.** `ChIJfYn3umKwnZMRWQElCsPkDJ4` aparecia como `Chijfyn3umkwnzmrwqelcspkdj4`. Quem copiasse da tela colava um valor que não existe.

## v2026.07.30-11

### Alterado
- **Sumiram as linhas que diziam "mudou" e mostravam a mesma coisa dos dois lados.** O Waze não manda um "o que mudou": manda o local inteiro com os valores propostos, então campos que ninguém tocou vinham junto carregando o valor atual e viravam linha (`BR-060 → BR-060`). Agora só entra na lista o que realmente mudou. A comparação é feita antes de qualquer formatação, de propósito: uma área pode mudar de forma e ser escrita igual na tela — na sua fila havia uma que andou 84 metros assim.
- **Quando o pedido não altera nada, o card agora diz isso** em vez de ficar mudo: *"Nada a alterar — os valores enviados são iguais aos atuais."* Só aparece quando de fato houve o que comparar; se o pedido não trouxe nenhum campo, nada é afirmado.

### Corrigido
- **Campo com estrutura interna aparecia como um bloco de JSON.** Um eletroposto mostrava o objeto inteiro só pra dizer que a rede tinha mudado de nome. Agora aparece só o que mudou lá dentro: `CHARGING_STATION.network: Porsche Smart Mobility GmbH → Ponto de Carga`.
- **E quando o que mudou lá dentro era uma lista, ela também virava JSON.** No mesmo eletroposto, a troca dos pontos de recarga eram dois blocos de 150 caracteres lado a lado. Agora é o mesmo verde-entra/vermelho-sai que o app já usa nos outros campos de lista, com o conteúdo legível: `+ portId TYPE2.11 · connectorTypes TYPE2 · count 2`.

## v2026.07.30-10

### Corrigido
- **O erro vermelho "ResizeObserver loop…" que aparecia ao abrir a foto.** Nada estava quebrado: era um aviso do navegador que o app mostrava como se fosse defeito, bem em cima do card. A causa era a própria vigia que decide se o card precisa rolar — ela mexia no layout no meio da medição, e no computador (onde a barra de rolagem ocupa espaço) isso se mordia a si mesmo. Agora a vigia mede primeiro e só depois mexe, e avisos do navegador que não pedem ação nenhuma ficam no console em vez de na sua frente.
- **A última linha do card ficava cortada e aparecia uma barra de rolagem por causa de poucos pixels.** Quem encolhia era o texto, com a foto intacta — e apertar o texto não ajudava, porque a foto reabsorvia o espaço na hora. Agora quem cede é a foto, que é o elemento que mais sobra. Nos cards de mudanças e de reporte nada muda: lá a lista continua sendo a única área que rola.

## v2026.07.30-09

### Corrigido
- **A barra de rolagem que aparecia no computador sem ter o que rolar.** Era um pixel a mais que não existia: a altura da foto quase nunca dá um número redondo, e as duas contas que decidem se o conteúdo cabe arredondam pra lados diferentes. Bastava isso pro card ficar com barra o tempo todo, e no celular ninguém via porque lá a barra é sobreposta. Agora o card só passa a rolar quando o conteúdo estoura de verdade — e continua vigiando, então girar o aparelho, aumentar a fonte do sistema ou dar zoom só no texto liga a rolagem na hora em que ela faz falta.

## v2026.07.30-07

### Adicionado
- **O botão voltar do aparelho agora fecha a foto e os diálogos**, em vez de sair do app. Veio de um retorno de editora: no ritmo do swipe, ir até o ✕ quebra a cadência. Vale para a foto ampliada e para todos os diálogos — fazer só na foto seria pior, porque você aprenderia que voltar fecha, tentaria em Filtros e sairia do app perdendo o que estava montando. No iPhone em modo app não existe voltar; lá o ✕ e o arrastar continuam.
- **A dica da foto ampliada agora conta que arrastar pra baixo fecha.** Esse gesto sempre existiu e não estava escrito em lugar nenhum.
- **O card mostra de onde veio o pedido e quem mandou**: o nível de quem enviou (L1…L6), se veio do site ou do app do celular, e quantos outros pedidos daquela mesma pessoa estão na fila. Um pedido de nível 1 feito dirigindo é uma coisa; um de nível 5 feito na mesa é outra — e quando alguém mandou 15, decidir sobre o primeiro costuma decidir sobre os outros.

## v2026.07.30-06

### Corrigido
- **Numa mudança com muitas linhas, o nome do campo sumia da vista.** O rótulo ficava centralizado na altura inteira do bloco: com dois pontos de entrada, a linha passava de 470px dentro de uma caixa de 106px, e o rótulo ia parar bem abaixo do que dá pra ver. Você rolava até lá e encontrava um bloco de texto sem saber de que campo era. Agora o rótulo fica sempre colado na primeira linha do seu valor.

## v2026.07.30-05

### Alterado
- **A categoria voltou a aparecer como o Waze a nomeia.** Na versão anterior eu havia traduzido as mais comuns, e estava errado: o Waze regionaliza categoria por país, então uma tabela fixa acerta no lugar onde foi medida e erra fora dele. O identificador original também é o que casa com o que você vê no WME. Quando houver uma fonte de regionalização, tentamos de novo.

## v2026.07.30-04

### Adicionado
- **Mudanças, reportes e pedidos de remoção agora aparecem para todo mundo.** Estavam atrás do Modo Desenvolvedor enquanto os cards não davam conta deles. O custo disso só ficou claro medindo uma fila de verdade: de 137 pedidos, **135 eram desses tipos** — o editor abria o app e via dois.

### Corrigido
- **Mudança de posição no mapa dizia `[object Object]`.** Agora diz quanto o ponto andou ("moveu 36 m") e, quando é uma área, quantos vértices ela ganhou ou perdeu. A distância é medida do centro da forma: medir do primeiro ponto fazia uma área que mudou parecer parada.
- **Campos de lista mostravam as duas listas inteiras** e você comparava de olho. Agora aparece só o que entrou e o que saiu: "Categorias: + Ao ar livre".
- **Os três motivos de reporte que existem de verdade não tinham tradução** — apareciam com o nome técnico do Waze. O único que estava traduzido não ocorre nenhuma vez na prática.
- **Horário de funcionamento e ponto de entrada apareciam como JSON.** Agora: "todos os dias · 00:00–00:00" e "Entrada · entrada -22.89161, -42.03520".
- **A categoria aparecia em MAIÚSCULAS_COM_UNDERLINE** na segunda linha de todo card. Agora é o nome legível.
- **O card de remoção repetia a própria frase** — no banner e na linha "Tipo:" logo abaixo — e em francês, em telas de 320px, a segunda ficava cortada.
- **Na tela mais baixa que existe, o card tinha duas áreas de rolagem**, o que atrapalha o gesto de pular. Agora tem uma só.

## v2026.07.30-02

### Corrigido
- **O botão ↗ do card abria o WME em português para todo mundo.** O endereço tinha o idioma cravado, então quem usa o app em inglês, espanhol ou francês clicava e caía numa interface que não é a dele. Agora abre o endereço oficial (`waze.com/editor`) e o Waze escolhe o idioma pela sua conta — que é quem deve decidir.

## v2026.07.30-01

### Adicionado
- **O app fala francês.** Todas as 309 mensagens, do card aos diálogos, avisos e mensagens de erro. Quem tem o navegador em francês passa a cair no francês sozinho, e o idioma está nos dois seletores (Filtros → Preferências e a Ajuda, que funciona mesmo sem estar conectado). Como nos outros, é **um** francês — quem tem o navegador em qualquer variante cai no mesmo idioma, do mesmo jeito que português do Brasil e de Portugal caem em um só.

### Corrigido
- **O app falava português com quem escolheu outro idioma sempre que dava erro.** Este é o mais sério da leva. As mensagens de erro nasciam prontas no servidor, em português, e a tela as mostrava direto — a tradução ao lado só era usada se o servidor não dissesse nada. Resultado: cookie recusado, sessão expirada, falha de conexão, código de pareamento errado ou pedido já tratado por outro editor apareciam **em português para quem usava o app em inglês, espanhol ou francês**. São 26 mensagens. Agora o servidor manda um código e quem escolhe a palavra é o app, no idioma de quem está lendo.
- **O aviso de acesso restrito também vinha em português** — e justamente para quem foi bloqueado, no momento em que a explicação mais importa. Ele repetia o seu perfil, que a tela já mostrava logo abaixo com os selos traduzidos.
- **Escolher um idioma no seletor podia ser ignorado.** O app tinha uma lista fixa de idiomas aceitos, separada da lista de traduções: qualquer idioma novo era reconhecido pelo navegador mas descartado quando escolhido à mão, voltando calado para o idioma do sistema. As duas listas agora são a mesma coisa.
- **Números e datas em francês saíam no formato inglês.** O idioma não tinha formato próprio declarado e caía no padrão do inglês sem avisar.
- **Mudança de posição no mapa aparecia como `[object Object]`.** Em todo o app, em qualquer idioma, desde sempre. Medido na fila de um editor de verdade: **33 de 142 pedidos** tinham mudança de geometria, e em todos eles a linha "Mudanças propostas" mostrava esse texto no lugar da coordenada. Agora mostra a coordenada (e, quando é uma área e não um ponto, também quantos vértices ela tem — sem isso, uma área que mudou nos outros cantos apareceria como se nada tivesse mudado).
- **Quatro campos apareciam com o nome técnico do Waze** (`ExternalProviderIDs`, `Services`, `LockRank`, `CategoryAttributes`) porque não tinham tradução. Agora têm, nas quatro línguas.
- **O nome, a descrição e os atalhos do app instalado estavam em português para todos.** O arquivo que o celular lê na instalação é o mesmo para o mundo inteiro, então não havia como traduzi-lo por pessoa: passou a ser neutro. Quem já instalou continua com o mesmo app (a identidade não mudou); o rótulo no celular acompanha na próxima atualização.
- **A lista de países era ordenada pela regra do português para todo mundo.** Ordenar agora acontece no idioma de quem está lendo. Medindo, ficou claro que hoje isso não muda nada visível — os nomes de país vêm do Waze **sempre em inglês**, e nenhuma das quatro línguas os ordena diferente. Fica certo para quando entrar um idioma que ordene de outro jeito.
- **No celular mais estreito (dobrável de 280px), o card de reporte em francês passava a rolar por dentro** — o que desliga o gesto de "pular". O título da seção quebrava em duas linhas onde as outras línguas cabem em uma.

## v2026.07.29-06

### Adicionado
- **A Ajuda agora tem "Privacidade e dados".** Em sete linhas: no servidor fica só o seu cookie do Waze, criptografado; nenhum dado de pedido é gravado em lugar nenhum; o prazo é de 21 dias ou até você sair; o que fica neste aparelho; que os seus cookies são credenciais e que o app nunca aprova nada; onde ela roda; e com quem falar para acessar ou apagar seus dados.
- **O diálogo de "Sair" avisa que sair do app não desconecta você do Waze.** Os seus cookies continuam válidos lá — quem quiser encerrar de verdade precisa sair também no Waze Map Editor, e agora o link está ali.

### Corrigido
- **"Sair" com a internet fora não engana mais.** A limpeza do aparelho sempre aconteceu; a do servidor falhava em silêncio. Agora ela é tentada de novo e, se ainda assim não completar, você é avisado do que ficou pendente — e de que expira sozinho em até 21 dias.
- **Sair ficou instantâneo.** Antes a tela esperava a resposta do servidor para limpar; agora o aparelho é limpo na hora (medido: 26ms) e a parte remota acontece em seguida.
- **O "Agora não" do convite de instalar também é apagado ao sair.** Era a única marca que ficava para trás.

## v2026.07.29-05

### Adicionado
- **O app agora avisa quem nunca usa o "Desfazer".** Se você deixou passar 20 pedidos seguidos sem desfazer nenhum, ele conta que dá para desligar a espera de 3 segundos — uma vez só, num aviso no topo que abre a preferência com um toque. Antes, o único aviso aparecia no momento exato em que você cruzava a cota de liberação; quem já estava acima dela quando esse aviso foi criado nunca soube que a opção existia. Eram justamente os editores mais ativos — os que mais perdem tempo com a espera.
- **A Ajuda passou a dizer que a opção existe.** Era o lugar onde alguém curioso iria procurar, e não estava escrito lá.

## v2026.07.29-04

### Corrigido
- **Os botões ✕/↑/✓ agora ficam sempre na tela.** Em quatro aparelhos medidos eles nasciam abaixo da dobra — 87px no Galaxy Fold, 92px com o celular deitado, 17px no iPhone SE, 3px no Galaxy S8+. E não dava para rolar até eles com o dedo no card, porque arrastar para cima é "pular": só rolando pela margem. A altura do card vinha de uma fração da janela e ignorava o que o cabeçalho e o placar já tinham ocupado; agora o card recebe **o espaço que sobra**. Onde já cabia, nada muda (Pixel 7, iPhone 14 Pro, iPad seguem com o card idêntico).
- **A página não rola mais em nenhum aparelho.** Rolagem de página disputa com o gesto de pular.
- **Com o celular deitado, os botões passaram para baixo da foto.** Assim o texto recebe a altura inteira do card e para de rolar por dentro nos quatro tipos de pedido.

### Alterado
- **O placar ficou mais enxuto em telas baixas**, devolvendo até 42px para o card — que é o produto do app. Os rótulos não encolheram: 11px é o piso de legibilidade.

## v2026.07.29-03

### Adicionado
- **O app agora convida você a instalá-lo na tela inicial — na hora certa.** O convite aparece no **"Tudo limpo!"**, o único momento em que você terminou a fila e não há próximo pedido esperando. Em qualquer outro lugar ele disputaria com o gesto. Um toque em "Agora não" e ele não volta mais.
- **Quem usa iPhone finalmente tem um caminho.** O Safari nunca oferece o botão de instalar (no iOS a instalação é manual), então o convite mostra os dois passos: **Compartilhar → Adicionar à Tela de Início**. Antes, quem entrava pelo QR do pareamento — que empurra justamente para o celular — não tinha instrução nenhuma.
- **Quem já instalou não é mais convidado.** O app passou a reconhecer que está rodando instalado, tanto no Android/desktop quanto no iPhone.

### Corrigido
- **O "Tudo limpo!" não corta mais o convite em tela pequena.** Medido: no Galaxy Fold o botão de instalar ficava fora da tela e, com o celular deitado, os passos do iPhone — a instrução, no aparelho que não tem botão. Onde falta espaço, sai a decoração (o selo verde repete o ✓ que o título já diz) e fica a ação. Em último caso o painel rola, com o aviso de que há mais conteúdo abaixo.

## v2026.07.29-02

### Alterado
- **O aviso de que o "Desfazer" virou opcional passou a ficar 20 segundos na tela**, em vez de 8. São 16 palavras para ler: em 8 segundos a mensagem sumia antes de muita gente terminar. Ficar mais tempo não custa nada desde que ele foi para o topo — medido em 3 aparelhos, os botões do card seguem livres durante os 20 segundos inteiros. Um toque continua abrindo as Preferências e dispensando o aviso.

## v2026.07.29-01

### Alterado
- **Desligar o "Desfazer" fica disponível bem mais cedo.** A cota de pedidos tratados caiu para menos da metade em todos os níveis: **L6 passou de 50 para 20**, L3 de 100 para 40, L1 de 300 para 120.
- **O aviso de que o "Desfazer" virou opcional mudou de lugar e de tempo.** Passou para o **topo da tela**, logo abaixo da barra, e agora fica **8 segundos** (era 6). No rodapé ele tapava os três botões do card — medido em iPhone SE e em notebook. Continua clicável: um toque abre as Preferências direto na opção, e dispensa o aviso.

## v2026.07.28-09

### Corrigido
- **O texto esmaecido continua legível.** Ele nasceu apagado demais na versão anterior (3,79:1, abaixo do mínimo de acessibilidade) e foi corrigido — agora 5,74:1 no tema claro e 8,15:1 no escuro. A verificação automática mede isso a cada mudança, nos dois temas.

## v2026.07.28-08

### Alterado
- **Pedido sem nome agora é identificado pelo endereço.** Antes o card estampava **"sem nome"** no maior texto da tela, e a única coisa que identificava o local — o endereço — ficava em cinza pequeno logo abaixo. Estava invertido. Agora o endereço ocupa o título, e um selo **SEM NOME** ao lado registra a falta, que continua sendo informação útil para decidir. Sem nome e sem endereço, aparece *(local sem nome)*.
- **Dá para saber o que é dado e o que é o app falando.** Tudo que o app escreve no lugar de um valor ausente agora vem entre parênteses e em itálico esmaecido — *(desconhecido)*, *(sem categoria)*, *(sem endereço)*. Antes um local chamado "sem nome" era indistinguível de um local sem nome.

## v2026.07.28-07

### Alterado
- **Durante os 3 segundos do "Desfazer", o próximo pedido fica travado.** Antes dava para tratar o seguinte enquanto o anterior ainda estava na janela de arrependimento — e isso despachava o anterior sem aviso. Pior: por acidente de layout, o aviso de "Desfazer" cobria os botões em **6 dos 8 aparelhos medidos**, então o comportamento mudava conforme a tela. Agora é regra, igual em todo lugar e por todos os caminhos (botão, gesto e teclado): os três botões ficam visivelmente desabilitados e a barra do aviso mostra quanto falta.
- **Isso custa tempo, e o número é medido:** com o "Desfazer" ligado, cada pedido leva no mínimo 2,4 segundos — uma fila de 200 vira **cerca de 8 minutos** só de espera. Com o "Desfazer" desligado (Filtros → Preferências, depois da cota), o mesmo percurso leva segundos.

## v2026.07.28-06

### Segurança
- **Um script injetado não consegue mais ler a sua sessão.** O app guarda o token de sessão no navegador e a política de segurança permitia executar script escrito direto na página — juntos, isso significava que uma única brecha bastava para roubar a sessão. Os dois blocos de script que estavam dentro do HTML viraram arquivos, e a política agora recusa script inline. Medido nos dois: no que está no ar, o script injetado executou e leu o token; agora é bloqueado.
- **A tela não pisca claro para quem usa tema escuro** — conferido quadro a quadro numa carga lenta, antes e depois. E o primeiro desenho da tela continua no mesmo tempo (992ms contra 996ms, com rede e processador lentos).

## v2026.07.28-05

### Corrigido
- **Fechar o app logo depois de tratar um pedido fazia a ação se perder — com o placar dizendo que ela aconteceu.** O "Desfazer" segura a ação por 3 segundos antes de mandar pro Waze, mas o contador já era somado e salvo na hora do gesto. Quem fechava a aba (ou trocava de app) nesses 3 segundos ficava com o pedido intacto no Waze e o número errado para sempre. Medido: **nenhuma** requisição chegava ao servidor. Agora a ação é despachada ao sair, e chega.
- **O aviso de "nova versão" falava português com todo mundo.** A tradução já existia nas três línguas; a mensagem simplesmente não a usava.

### Nota para quem edita o projeto
- O `CLAUDE.md` dizia que a janela do "Desfazer" era de 5 segundos; o código sempre usou 3. Corrigido, e agora um teste compara as constantes do documento com as do código a cada mudança.

## v2026.07.28-04

### Corrigido
- **O app falava português com quem escolheu inglês ou espanhol.** No card de atualização, os nomes dos campos (`Nome`, `Telefone`, `Descrição`) e os valores especiais (`(vazio)`, `Sim`/`Não`) vinham prontos do servidor, em português, no meio de uma interface traduzida. O mesmo com os tipos de pedido: um local novo aparecia como "Novo Local" em qualquer idioma. Agora tudo isso é traduzido de verdade nas três línguas. Termo que ainda não conhecemos continua aparecendo — em inglês, nunca escondido.
- **Nenhuma mudança proposta fica mais escondida.** O card mostrava no máximo 4 e resumia o resto em "+N mais" — e essas não apareciam nem rolando. Agora a caixa lista todas; ela já rola e avisa que rola.
- **A caixa que rola agora funciona com teclado e leitor de tela.** Ela é o único caminho para ver o resto das mudanças, mas não tinha nome nem lugar na ordem do Tab: só era alcançável por um recurso recente do Chrome, que o Safari/iPhone não tem.

### Adicionado
- **Verificação automática em navegador de verdade a cada mudança.** Antes de qualquer alteração ir pro ar, o card é desenhado em 3 aparelhos × 3 idiomas × 3 tipos de pedido e medido: rolagem no lugar errado, botão pequeno demais, texto vazando, área sem nome, idioma trocado. Os testes antigos liam o código; este olha a tela.

## v2026.07.28-03

### Corrigido
- **Reportes vinham em branco.** O card de um reporte mostrava só "Reporte (Sinalização)" e quem reportou — nem o motivo, nem o que foi reportado. O WME, no mesmo pedido, mostra "Foto sinalizada" e "Motivo da marcação: Inapropriado". O app lia apenas o campo de comentário livre, que quase sempre vem vazio; o motivo mora em outro campo, que ninguém lia desde a versão em PHP.

### Adicionado
- **O card diz o motivo do reporte** — "Inapropriado" e afins — em português, inglês e espanhol. Motivo que ainda não conhecemos aparece com o nome original, nunca é escondido.
- **🚩 na foto denunciada.** Reporte de foto num local com várias fotos deixava você adivinhando qual era. Agora a foto reportada tem borda rosa, o marcador 🚩 e o carrossel já abre nela. Está na Legenda, dentro da Ajuda, ao lado do ✨ da foto nova.
- **O Tipo diz "Foto sinalizada"** quando o reporte é de uma foto, em vez do genérico "Reporte (Sinalização)".

## v2026.07.28-02

### Corrigido
- **"Mudanças propostas" mostrava linhas que ninguém propôs.** Num pedido de atualização apareciam `Id` e `UpdatedOn` junto da mudança de verdade — o WME oficial mostra só a mudança. `Id` é a identificação do local (a mesma antes e depois) e `UpdatedOn` é o carimbo de "última modificação", que muda porque a edição acontece, não porque alguém pediu. Os dois vinham porque o Waze devolve o local inteiro com os valores novos, não só o que mudou. Reportado com o caso do *Estádio Gigante do Itiberê*, em Paranaguá: o app listava 3 mudanças, o editor do Waze listava 1.
- **Isso podia esconder mudança de verdade.** O card mostra até 4 mudanças e resume o resto em "+N mais" — com duas linhas de ruído no meio, um pedido com 4 alterações reais mostrava só 2 delas.

## v2026.07.28-01

### Corrigido
- **A barra de rolagem sumiu do card — e com ela o conflito com o gesto de "pular".** O card inteiro rolava, escondendo até 423px de texto, e enquanto rolava o arraste pra cima deixava de pular: em vez de tratar o pedido, você rolava a página. Pior: isso acontecia em **25 das 32 combinações** de aparelho × tipo de pedido que medimos, ou seja, era o comportamento normal em pedidos de atualização e reportes, não a exceção. Agora só a caixa da vez rola ("Mudanças propostas" ou "Reporte do usuário"), e ela nunca rouba o gesto — em todo o resto do card, arrastar pra cima pula, sempre.
- **A caixa que rola agora avisa que rola.** A borda de baixo esmaece enquanto ainda tem coisa embaixo e volta ao normal quando chega no fim. Antes o texto era só cortado, e quem não adivinhasse não via o resto.
- **"Mudanças propostas" e "Reporte do usuário" ganharam muito mais espaço.** Tinham teto fixo (128px e 96px); agora ocupam toda a sobra do card. Num Pixel 7, o reporte passou de 96 para **~250px** — a maioria dos reportes cabe inteira sem rolar nada.

### Alterado
- **Tipo e Criador viraram uma linha cada, no mesmo desenho da linha de Marca.** Eram dois cartões que sozinhos comiam 139px — mais que a lista de mudanças inteira — para dizer duas coisas curtas.
- **O Tipo parou de repetir a lista de mudanças.** Num pedido de atualização ele mostrava "Atualização: Id, Nome, Telefone, EntryExitPoints, UpdatedOn" — os mesmos campos que a caixa logo abaixo já lista, com os valores. Agora diz só "Atualização". Quem usa leitor de tela continua ouvindo o detalhe.
- **Telas baixas (iPhone SE, Galaxy Fold, janela apertada) ficaram mais compactas** — só respiro, nenhuma informação some e nenhum botão encolhe.
- **Com o celular deitado, a foto vai para o lado do texto** em vez de ficar em cima. Empilhado, a foto sozinha comia 40% de um card de 334px e não sobrava nada para o texto.

## v2026.07.27-15

### Corrigido
- **O código e o QR de pareamento sumiam da tela só se você usasse o botão "Fechar".** Fechando com Esc ou clicando fora, eles ficavam desenhados — e o contador seguia rodando em segundo plano pelo resto da sessão. Agora qualquer forma de fechar limpa tudo: código de pareamento é credencial e não tem por que ficar na tela depois de fechado.
- **O histórico crescia para sempre**, um registro por dia, sem limite — e ele é regravado inteiro a cada pedido tratado. Agora guarda pouco mais de um ano de detalhe; o **Total continua contando tudo desde sempre**, como antes.
- **Na instalação em servidor próprio**, códigos de pareamento gerados e nunca usados ficavam 21 dias no disco em vez dos 5 minutos que valem.

## v2026.07.27-14

### Adicionado
- **QR code para entrar no celular.** No computador, "Conectar outro aparelho" agora mostra um QR: aponte a câmera do celular e pronto — sem digitar código, sem decorar caminho de menu, sem decidir como mandar o link pra você mesmo. O código de 6 caracteres continua ali embaixo para quem não tem câmera à mão.
- **A tela de entrada no celular agora diz o que é preciso.** Quem abre o app direto no telefone, sem nunca ter entrado num computador, não tinha caminho nenhum — e o app não avisava: a pessoa tentava as três opções, falhava nas três e achava que o erro era dela. Agora a primeira coisa que aparece é: *a sessão começa num computador*.

### Alterado
- **Os textos do pareamento encolheram.** Cada tela explicava o que fazer no outro aparelho, que não está na sua frente. Com o QR, quase não sobra o que explicar.

## v2026.07.27-13

### Alterado
- **O espaço entre a barra do topo e o placar diminuiu.** Era 24px de margem, mas o que o olho enxerga é a distância até o número: 35px contando o padding do cartão e a entrelinha. Agora são 19px — e o card ganhou mais 24px. Num notebook 1366×768 o card foi de 577 para **601px**; num iPhone SE a rolagem da página caiu de 58 para **34px**.

## v2026.07.27-12

### Alterado
- **O placar (Lidos · Rejeitados · Pulados · Restam) ficou mais enxuto e o card cresceu.** O produto do app é o card, e cada pixel acima dele era pixel a menos de foto. O placar foi de 87 para 67px e o espaço morto ao redor caiu junto — no total, **44px a mais de card** em toda tela. Os números continuam grandes e empilhados: o placar segue legível de relance.
  - Num notebook 1366×768, o card foi de 533 para **577px**.
  - Num iPhone SE, a rolagem da página caiu de 102 para **58px**; no celular deitado, de 177 para **133px**.

### Corrigido
- **Havia 16px de espaço vindo de elementos invisíveis.** Dois elementos usados só por leitores de tela empurravam o placar para baixo sem aparecer na tela.

## v2026.07.27-11

### Corrigido
- **Sumiu a barra de rolagem que aparecia dentro do card.** Em notebook de tela mais baixa, o bloco de texto rolava por apenas 12px enquanto a foto estava folgada — quem devia ceder era a foto. Agora ela cede primeiro, e a barra não aparece.
- **A página parou de rolar em notebook.** Num 1366×768 sobravam 82px pra fora da tela: dava barra lateral e rolagem que disputava com o gesto de pular. O card agora ocupa exatamente o espaço que sobra. No celular nada muda, nem em pé nem deitado.

## v2026.07.27-10

### Corrigido
- **A informação do CRIADOR podia ficar cortada, sem jeito de ver.** Em celular menor (iPhone SE e parecidos), a última linha do card era engolida pela borda e não havia rolagem nenhuma — nem arrastando. Agora o texto rola quando não cabe.
- **Sobrava um vão branco enorme embaixo dos dados** em pedidos curtos (um "Novo Local" sem mudanças propostas): 113px de nada num Pixel 7, quase um quinto do card.

### Alterado
- **A foto agora usa o espaço que sobra.** Ela era fixa em 208px de altura enquanto o texto ficava com toda a folga — por isso o vão. Agora é o contrário: a foto cresce quando o pedido tem pouca informação (chega a **298px, +43%**) e cede quando tem muita. Como é a foto que você olha pra decidir, o espaço vai pra onde importa. Os botões continuam exatamente no mesmo lugar em todos os cards.

## v2026.07.27-09

### Corrigido
- **O código de pareamento aparecia de um jeito e era pedido de outro.** A tela mostrava `6C4-97S` e o campo sugeria `ABC123`, sem hífen — dava pra ficar na dúvida se o traço entrava ou não. Agora o campo assume o mesmo formato: digitou 3 caracteres, o traço entra sozinho. Tanto faz digitar com ou sem ele, e colar direto o que está na tela funciona.
- **"Marcar em lote" perguntava uma coisa e o botão dizia outra** ("Marcar como lido os N pedidos?" com botão "Marcar lidos"). O botão agora repete o verbo da pergunta.
- **A tela de sair falava em "dispositivo"** enquanto o resto do app fala em "aparelho".

## v2026.07.27-08

### Alterado
- **Quem não fala português, inglês ou espanhol agora vê o app em inglês** (antes via em português). A mudança não afeta ninguém que já era atendido — brasileiro, americano e hispano-falante continuam vindo da detecção do navegador. Ela vale só para o resto: francês, alemão, italiano, japonês, russo, holandês, chinês.

### Adicionado
- **Dá pra trocar o idioma sem estar logado.** O seletor existia só em Filtros → Preferências, e o botão de Filtros só aparece depois de entrar — ou seja, quem caísse num idioma que não lê precisaria fazer login lendo instruções que não entende. Agora há um seletor também no menu de Ajuda (ⓘ), que fica visível o tempo todo. Os dois ficam em sincronia.

## v2026.07.27-07

### Alterado
- **Passamos o app inteiro pela régua de acessibilidade (Material Design 3 + Apple HIG)** e ajustamos tudo que não passava, em 5 aparelhos × 13 telas × claro/escuro × pt/en/es:
  - **Botões coloridos ficaram legíveis.** "Aplicar", "Entrar", "Confirmar" e os botões da tela de entrada tinham texto branco sobre um azul claro demais — a leitura ficava fraca especialmente no sol. Agora o fundo é mais fundo no tema claro e, no escuro, o botão fica claro com texto escuro.
  - **Nenhum texto abaixo de 11px**, e todos os tamanhos passaram a acompanhar a preferência de tamanho de fonte do seu celular (antes alguns ficavam fixos e ignoravam esse ajuste).
  - **Mais respiro entre os botões do topo**, pra diminuir toque errado.

### Corrigido
- **O botão "Entrar com um código" estava com o texto na cor errada** no celular — devia ser branco sobre o fundo colorido e vinha escuro. Pelo mesmo motivo, o botão de upload continuava colorido quando já devia ser discreto.
- **"Conectar outro aparelho" estava espremido ao lado do X** no menu de Ajuda, ocupando um terço da largura. Agora ocupa a linha inteira, logo abaixo do título.

## v2026.07.27-06

### Corrigido
- **O teclado cobria o campo em "Entrar com um código".** Ao tocar no campo, o teclado subia por cima do diálogo e escondia o código e os botões, sem nada indicando o que fazer. Agora o diálogo sobe junto com o teclado e, se ainda assim faltar espaço, rola por dentro.
- **A extensão do Chrome não aparece mais no celular.** Ela só instala no computador, mas vinha em destaque na tela de entrada do telefone — e ainda marcada como "recomendado", mandando justamente pro caminho que não funciona ali. No celular a primeira opção passa a ser "Entrar com um código", que é a feita pra isso. No computador nada muda.
- **A barra "Instalar" do navegador parou de ficar grudada no rodapé.** Ela cobria parte da tela o tempo todo, inclusive por cima dos diálogos. Agora instalar o aplicativo é um botão dentro do menu de Ajuda (ⓘ), que aparece só quando dá pra instalar — você escolhe a hora.

## v2026.07.27-05

### Alterado
- **A versão saiu do rodapé e foi pro fim do menu de Ajuda (ⓘ).** O rodapé fixo custava 40px de rolagem em toda tela e não deixava o card nem um pixel maior. Num iPhone 14 Pro esses 40px eram **65% de toda a rolagem da página** — agora o app praticamente não rola, e rolar deixa de disputar com o gesto de "pular". O ⓘ está no topo mesmo sem estar logado, então continua fácil dizer que versão você está usando.

### Corrigido
- **O Modo Desenvolvedor era impossível de desbloquear.** Os 7 toques na versão nunca chegavam ao fim: o aviso "faltam 3 toques" aparecia por cima da própria versão e passava a receber os toques no lugar dela — em qualquer aparelho, desde sempre. Agora o aviso aparece **ao lado** da versão.
- **O placar 2×2 ficou mais compacto** em telas bem estreitas (abaixo de 360px), devolvendo parte da altura que a segunda fileira custou.

## v2026.07.27-04

### Corrigido
- **Os rótulos do placar (Lidos · Rejeitados · Pulados · Restam) se encostavam em celular estreito.** Em telas de até 375px "Rejeitados" invadia "Pulados" — e em espanhol, onde a palavra é "Rechazados", isso acontecia em quase todo celular. Agora o rótulo é um pouco menor no telefone e, abaixo de 360px, o placar se organiza em **2×2** em vez de 4 colunas espremidas. Nada foi encurtado nem abreviado.

## v2026.07.27-03

### Alterado
- **A tela de entrada agora se adapta ao aparelho.** No celular, "Entrar com um código" passa a ser a **primeira** opção e com destaque — antes vinha por último, depois de duas opções que praticamente não funcionam em telefone (subir arquivo e colar cookies). No computador, a ordem continua a de sempre. Nada foi escondido: todas as opções seguem disponíveis nos dois, só mudou a ordem.
- **Os textos não falam mais em "celular" e "computador"** onde isso confundia. Virou **"Conectar outro aparelho"** e **"Entrar com um código"** — antes o celular mostrava "Usar no celular" e o computador mostrava "tenho um código do computador", cada um oferecendo justamente o que não fazia sentido ali.
- **"Conectar outro aparelho" saiu do fundo do menu de Ajuda** e agora aparece logo no topo, sem precisar rolar.

## v2026.07.27-02

### Adicionado
- **Dá pra entrar no celular sem copiar cookies.** Copiar cookies num telefone é quase impossível — agora você entra **uma vez no computador** e traz a sessão pro celular com um código de 6 caracteres:
  1. No computador: menu de ajuda → **"Usar no celular"**
  2. No celular: **"Tenho um código do computador"** e digite

  Ou toque em **copiar link** e mande pra você mesmo: abrindo no celular, entra direto, sem digitar nada. O código vale **5 minutos** e serve **uma única vez**; a sessão do computador continua funcionando normalmente. Depois disso, o celular tem os mesmos 21 dias de validade de sempre.

### Corrigido
- **Diálogos apareciam pela metade durante o carregamento.** Abrir Filtros (ou qualquer outro diálogo) enquanto a fila estava buscando fazia a silhueta de carregamento cobrir o meio da janela. Oito diálogos afetados.

## v2026.07.27-01

### Alterado
- **Ficou bem mais fácil liberar o "Permitir desfazer ações".** A cota caiu de 3000 pedidos para **300**, dividida pelo seu nível de editor:

  | Nível | Pedidos |
  |---|---|
  | L1 | 300 |
  | L2 | 150 |
  | L3 | 100 |
  | L4 | 75 |
  | L5 | 60 |
  | L6 | 50 |
  | Staff | isento |

  A regra antiga pedia cerca de **100 minutos de swipe contínuo** para um L1 — na prática ninguém chegava lá, e o que deveria ser um degrau virou um muro. Só contam **Lidos e Rejeitados** (pular não conta, porque não treina o cuidado com ação que altera o mapa).

### Adicionado
- **Aviso quando você desbloqueia.** Antes o desbloqueio era invisível: você cruzava a cota e nada acontecia — só descobriria por acaso, abrindo os filtros. Agora cai confete sobre a fila e aparece um aviso dourado; **tocar nele leva direto ao interruptor**, já com a linha destacada, em vez de mandar você procurar.
- O aviso toca **uma vez só**. E quem já estava acima da cota antes desta versão não recebe parabéns por trabalho anterior — a comemoração é para quem cruzar daqui em diante.

## v2026.07.26-01

### Adicionado
- **Selos de gesto no card.** Arrastando, aparece um carimbo dizendo o que vai acontecer: **✕ Rejeitar**, **✓ Lido** ou **↑ Pular**, na cor do gesto e crescendo conforme você se compromete. O "Pular" (arrastar pra cima) era o único gesto **sem nenhum retorno visual** — agora tem. Os botões e o teclado também acendem o selo, então o mesmo gesto dá o mesmo retorno por qualquer caminho.
- **Mola na entrada do card.** O próximo pedido sobe com um leve pulo, em vez de simplesmente aparecer.
- **Números que reagem.** O contador dá um pulinho quando muda (é o que se vê num +1) e conta subindo quando o salto é grande (a fila carregando de 0 a 191).
- **Comemoração no "Tudo limpo!"** — confete quando você zera a fila. Só toca se você de fato tratou algo na sessão: abrir o app numa fila já vazia não é conquista.

### Corrigido
- **O card não voltava mais pro português.** Quem usava o app em inglês ou espanhol via o card inteiro (Categorias, Endereço, Tipo, Criador, botões) reverter pro português **a cada swipe**. São 25 textos no elemento mais importante da tela. Causa: o card é montado a partir de um molde que o tradutor não alcançava.

### Sobre o ritmo
- Nenhuma dessas animações entra **entre** o seu swipe e o próximo card. Todas rodam em cima de tempo que já ia ser gasto de qualquer jeito — o backlog continua sendo limpo na mesma velocidade. Quem usa o sistema com "reduzir movimento" ligado não vê animação nenhuma; os selos continuam aparecendo, porque ali é informação e não enfeite.

## v2026.07.25-01

### Corrigido
- **A data no rodapé estava errada.** As duas versões publicadas em 25/07 saíram carimbadas como `2026.07.24` — a revisão foi incrementada sem reconferir o dia. Como o número serve justamente pra dizer *de quando* é a versão que está no seu celular, ele estava mentindo. Nenhuma mudança de comportamento no app; só o carimbo corrigido.

### Sobre a versão anterior (v2026.07.24-03, publicada em 25/07)
- Liberado na política de segurança (CSP) o script de analytics que o Cloudflare injeta. Antes ele era bloqueado: sobrava um erro no console a cada carregamento e nenhuma estatística coletada.

## v2026.07.24-02

### Adicionado
- **Contador "de N na região"** abaixo de *Restam*: aparece quando existem pedidos na sua região que você **não tem permissão de editar**. Eles nunca entraram na fila (o app não mostra card que você não consegue tratar), mas até agora sumiam sem explicação — a diferença pro número do WME parecia um bug. Passe o mouse/toque pra ver quantos são.
- **Atalhos na PWA**: segurando o ícone do app aparecem *Filtros* e *Atualizar*, que abrem direto na ação.
- **Screenshots no instalador**: a tela de instalação da PWA agora mostra prévias do app.

### Alterado
- **Tailwind pré-compilado**: o CSS deixou de ser gerado no seu navegador a cada carregamento. São **407 KB a menos** pra baixar e nada de compilar no celular. Como efeito colateral de segurança, a política de conteúdo (CSP) não precisa mais liberar `unsafe-eval`.
- **Fonte Inter auto-hospedada**: o app não busca mais nada no Google Fonts — carrega mais rápido, funciona offline de verdade e para de vazar sua visita pra um terceiro.

### Interno
- Dark mode migrado dos overrides globais com `!important` para variantes `dark:` por elemento. Refactor puro, validado por comparação de captura de tela pixel a pixel (light e dark, incluindo estados de *hover*): **nenhuma mudança visual**.

## v2026.07.24-01

### Corrigido
- **Places que voltavam mesmo depois de marcados como lidos** (Batalhão PMDF, Padaria do Moinho, Praia de Tarituba e outros). O filtro de "não lidos" do Waze é por *local*, não por *pedido*: bastava um pedido irmão invisível no app (ex.: alteração de categoria) pra o local inteiro voltar, e o app re-emitia a foto **já lida** como card novo. Agora pedido já lido nunca vira card de novo.

### Alterado
- Modal **Filtros e Preferências** reorganizado em 3 abas (*Filtros* · *Preferências* · *Histórico*), com rodapé contextual. Preferências (idioma, desfazer, modo dev) passam a valer **na hora** — antes, trocar o botão e fechar no X perdia a mudança em silêncio.
- Janela de **desfazer** reduzida de 5s para 3s: o swipe rápido voltou a fluir sem perder a rede de segurança.

## v2026.07.18-02

### Adicionado
- **Três idiomas: português, inglês e espanhol**, com seletor no modal de filtros (detecta o idioma do navegador na primeira visita).
- **Filtro por categoria** e **ordenação** (mais recentes / mais antigos primeiro — útil pra atacar backlog histórico).
- **Histórico acumulado** de ações (hoje / semana / mês / total).

### Acessibilidade
- Título principal vira texto de leitor de tela ao logar, botão de tema anuncia seu estado, modal de colar cookies rola quando o conteúdo é grande.

## v2026.07.18-01

### Adicionado
- **Licença GPL-3.0** e **CI no GitHub Actions** (checagem de sintaxe, testes e trava do bump de versão).
- Suíte de testes sem dependências (`node --test`) cobrindo criptografia/sessão, categorização de erro do Waze e filtro de cookies.
- **Versionamento por serial de zona DNS**, visível no rodapé.

### Corrigido
- Auditoria completa do projeto: 60 correções de P0 a P3 (segurança, corrida de estado, acessibilidade, PWA).

## v3.0 — Backend em JavaScript

### Alterado
- Backend migrado de **PHP + Apache** para **JavaScript puro** rodando em Cloudflare Workers (com adaptador Node para VM). Mesma lógica nos dois ambientes, zero dependências, sem build.
- Sessões com **AES-256-GCM**; cookies do Waze nunca mais trafegam depois do login.

### Corrigido
- **Login falhando com HTTP 400**: o app mandava *todos* os cookies do navegador (~30 KB, 41 domínios) pro Waze. Agora só os de `waze.com` — corrige o login e para de vazar credenciais de terceiros.

## Versões anteriores (2.x)

- Overhaul de interface com as réguas Material 3 e Human Interface Guidelines.
- **Modo Desenvolvedor** (7 toques na versão do rodapé).
- **Gate de experiência** no botão "Permitir desfazer ações": editores novatos não conseguem desligá-lo antes de pegar ritmo.
- Um card por **pedido**, não por local — fim da primeira encarnação do bug "place volta".
- Carrossel completo nas fotos, com a foto nova destacada.
- Correção de "F5 não atualiza no celular": alinhamento das três camadas de cache (service worker, cache do navegador e servidor).
- Categorização de corrida entre editores: quando outro editor trata o mesmo pedido antes, o app mostra "já tratado por outro editor 👍" em vez de erro.

---

## Versões publicadas sem entrada própria
Quinze seriais chegaram à `main` sem título neste arquivo (achado da rodada 31); a lista sai do `git log -- js/version.js` e cada linha é o assunto do PR que a publicou. O detalhe de cada um está no PR e, para o offline (#232) e a pilha (#223), nas correções que vieram depois (v2026.09.22-02 e seguintes).

- `v2026.09.06-03` — CLAUDE.md: a recusa automática entra na lista dos portões destrutivos (#197)
- `v2026.09.09-01` — Entrada cai pra L2+AM e o gate do Desfazer pra base 60 (#198)
- `v2026.09.09-03` — Diagnóstico: a camada COMPUTADA e as sentinelas (#200)
- `v2026.09.10-01` — Faixa "já lido" no card, e a sentinela que acusava modal aberto (#201)
- `v2026.09.10-06` — Diagnóstico: replay, consulta pelo token, zip, diário sem portão — e o registro de compatibilidade (#203)
- `v2026.09.10-07` — A idade do pedido dizia "há 9m" para NOVE MESES (#204)
- `v2026.09.11-01` — "Pular guarda o pedido": o ↑ pode marcar a estrela do editor no WME (#207)
- `v2026.09.11-02` — O anel de autores rejeitados sobe de 4.000 para 6.000 (#208)
- `v2026.09.19-02` — A pilha do próximo pedido + conserta a regressão da #215 (Desfazer quebrado em produção) (#223)
- `v2026.09.21-02` — A tela de falha para de mentir: "RESTAM —", e a rede voltando não perde o que estava na fila (#229)
- `v2026.09.21-03` — Resposta que CHEGA é prova de rede: o terceiro gatilho da fila de saída (#230)
- `v2026.09.21-07` — O mapa só se desenha quando a caixa existe — nos DOIS cards da pilha (#231)
- `v2026.09.21-08` — Disponível offline: o trabalho sobrevive à sombra de sinal (#232)
- `v2026.09.22-01` — O mapa voltou, o offline enche — e a camada de teste que faltava (#233)
- `v2026.10.15-04` — Volta ao código de 25/09 (fe61d54) para comparar com o de agora (v2026.10.15-04) (#275)

