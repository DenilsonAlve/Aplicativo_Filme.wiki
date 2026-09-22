# HOME
<img width="561" height="671" alt="WhatsApp Image 2026-09-22 at 18 43 23" src="https://github.com/user-attachments/assets/f3f77e09-a923-472d-a57d-b1e8c0ffcf31" />

## HomeScreen (Tela Principal)
Finalidade: Apresentar a interface inicial do aplicativo, exibir o pôster do filme e fornecer botões de navegação para as outras seções (História, Elenco e Curiosidades).

Widgets Utilizados:

* Scaffold (Estrutura base da tela)

* AppBar e Text (Barra superior e título)

* Padding e Column (Espaçamento interno e alinhamento vertical dos elementos)

* Expanded (Faz a imagem ocupar o espaço disponível)

* ClipRRect (Arredondamento das bordas da imagem)

* Image.network (Renderização da imagem via URL)

* SizedBox (Espaçamento entre os elementos)

* ElevatedButton e Text (Botões de navegação e seus textos)

## Classes, Atributos e Métodos Associados:

* Barra superior: AppBar.title (recebe o Text), AppBarTheme.backgroundColor (definido no ThemeData global com a cor #8B0000).

* Pôster: ClipRRect.borderRadius (BorderRadius.circular(12)), Image.network.fit (BoxFit.contain), loadingBuilder e errorBuilder (tratamento de carregamento e erro com CircularProgressIndicator e Icon).

* Botões: ElevatedButton.styleFrom (com minimumSize: Size(double.infinity, 40) e backgroundColor: Color(0xFF8B0000)), ElevatedButton.onPressed (chamando Navigator.push com MaterialPageRoute para abrir cada tela).

***

# ELENCO
<img width="568" height="673" alt="WhatsApp Image 2026-09-22 at 18 43 23 (2)" src="https://github.com/user-attachments/assets/131bb21e-3dda-4c9a-aaeb-d9a6fa50acfc" />

## ElencoScreen
Finalidade: Carregar e exibir uma lista com os atores, papéis, fotos (atores e respectivos personagens) e links externos para a Wikipedia dos atores.

Widgets Utilizados:

* Scaffold, AppBar e Text (Estrutura e barra superior)

* FutureBuilder (Carregamento assíncrono do arquivo JSON)

* Column, Padding e Expanded (Organização do layout principal)

* ListView.builder (Lista rolável e otimizada de itens)

* Container (Cartão branco de fundo com bordas arredondadas)

* Row (Alinhamento lado a lado dos dados do ator e do personagem)

* ClipRRect (Arredondamento circular das fotos)

* Image.network (Exibição das imagens com tratamento de erro)

* Icon (Seta indicativa Icons.arrow_forward_rounded e ícone de erro Icons.person)

* GestureDetector e Text (Link clicável com sublinhado)

* ElevatedButton (Botão para retornar)

## Classes, Atributos e Métodos Associados:

* Dados em segundo plano: Chamada do método _carregarElencoJson(), que utiliza rootBundle.loadString('assets/json/elenco.json') e jsonDecode.

* Tratamento de Estado: FutureBuilder.future e FutureBuilder.builder (verifica snapshot.hasData e exibe CircularProgressIndicator).

* Avatar das Fotos: ClipRRect.borderRadius (BorderRadius.circular(40)), Container.width / height (75), Image.network.fit (BoxFit.cover).

* Link Externo: GestureDetector.onTap chamando launchUrl(Uri.parse(item['wiki']), mode: LaunchMode.externalApplication).

* Botão Voltar: ElevatedButton.onPressed disparando Navigator.pop(context).

***

# LORE
<img width="561" height="675" alt="WhatsApp Image 2026-09-22 at 18 43 23 (1)" src="https://github.com/user-attachments/assets/6eeb108c-5622-4ec6-9dcf-ab4d30119622" />

## HistoriaScreen
Finalidade: Exibir o resumo em texto sobre a história do filme.

Widgets Utilizados:

* Scaffold, AppBar e Text (Estrutura e cabeçalho)

* Padding e Column (Espaçamento do conteúdo)

* Expanded (Garante que a área do texto ocupe o espaço até o botão)

* SingleChildScrollView (Permite rolar o texto se ele ultrapassar a altura da tela)

* Text (Exibição dos parágrafos da história)

* SizedBox (Espaçamento)

* ElevatedButton (Botão de retorno)

## Classes, Atributos e Métodos Associados:

* Recebimento de Dados: Atributo de classe final String historia injetado pelo construtor const HistoriaScreen({super.key, required this.historia}).

* Estilização de Texto: Text.style com TextStyle(fontSize: 14).

* Ação de Voltar: ElevatedButton.onPressed disparando Navigator.pop(context).

***

# CURIOSIDADES
<img width="563" height="673" alt="WhatsApp Image 2026-09-22 at 18 43 23 (3)" src="https://github.com/user-attachments/assets/20d3d649-a7cb-47d4-afe1-2e7387324eb6" />

## CuriosidadesScreen
Finalidade da Tela: Ler os dados do arquivo .JSON e exibir uma lista contendo fatos e a fonte de referência no topo.

Widgets Utilizados:

* Scaffold, AppBar e Text (Estrutura da página)

* FutureBuilder (Processamento do arquivo de curiosidades)

* Padding e Column (Organização geral)

* GestureDetector e Text (Link da fonte original)

* Expanded e ListView.builder (Lista com rolagem dos cards)

* Container (Caixa visual de cada curiosidade)

* ElevatedButton (Botão para retornar)

## Classes, Atributos e Métodos Associados:

* Dados: Método local _carregarCuriosidadesJson() via rootBundle.loadString('assets/json/curiosidades.json').

* Link da Fonte: GestureDetector.onTap associado a launchUrl abrindo a URL oficial da Disney.

* Cartões da Lista: Container.decoration (BoxDecoration com BorderRadius.circular(8.0)), Column.crossAxisAlignment (CrossAxisAlignment.start para alinhar os textos à esquerda).

* Ação de Voltar: ElevatedButton.onPressed associado ao método Navigator.pop(context).