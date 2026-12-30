# `THREAT INTELLIGENCE // CAMPAIGN OVERVIEW`

**CASE ID:** AA21-148A  
**CLASSIFICATION:** THREAT RESEARCH  
**DOCUMENT:** CAMPAIGN OVERVIEW

---

## `01 // CAMPAIGN IDENTIFICATION`

- AA21-148A
- Data de publicação: 05/28/2021 05:52 PM EDT
- Responsáveis pela campanha: Cybersecurity and Infrastructure Security Agency (CISA) e FBI

---

## `02 // THREAT CONTEXT`

- Em 28/05/2021 cibercriminosos exploraram uma conta de usuário comprometida da empresa Constant Contact, uma empresa legítima e de confiança conhecida por ser uma empresa de Software de marketing por e-mail. Após conseguir explorar o usuário da respectiva empresa o atacante enviou mais de 7.000 e-mails de phishing para mais de 7.000 contas aproximadamente mais de 350 organizações governamentais, OIGs e ONGs. Os e-mails continham um link legítimo da Constant Contact, que ao clicar redirecionava para uma URL maliciosa, onde um arquivo ISO malicioso era instalado no computador da vítima.
- O principal objetivo dos atacantes era estabelecer acesso inicial persistente e controle remoto sobre as redes das vítimas para fins de pós-exploração e coleta de inteligência (espionagem), utilizando o implante malicioso Cobalt Strike Beacon.
- O contexto da campanha é uma operação de ciberespionagem geopolítica ocorrida em maio de 2021, Fontes abertas apontam para um grupo russo APT29 (Nobelium) como uma continuação de suas atividades após o ataque à cadeia de suprimentos da SolarWinds, entretanto a CISA e o FBI não confirmaram essa hipótese.

---

## `03 // ATTACK VECTOR`

- Ao Arquivo ISO malicioso ser baixado e instalado no computador da vítima, o arquivo continha uma Biblioteca de Ligação Dinâmica (DLL) maliciosa nomeada "Documents.dll", que é implante personalizado do Cobalt Strike Beacon versão 4, um arquivo de atalho malicioso que executa o carregador do Cobalt Strike Beacon em conjunto um PDF de Isca Benigno intitulado “Ameaças Estrangeiras às Eleições Federais dos EUA de 2020” com o nome de arquivo “ICA-declass.pdf” era baixado.
- O Cobalt Strike Beacon, é uma ferramenta de Post-exploitation (pós-exploração) comumente usada por invasores para manter comunicação contínua com Servidores de Comando e Controle (C2), para assim movimentar-se lateralmente na rede(pivoting) e assim Roubar credenciaise exfiltrar dados sigilosos.
- O e-mail não continha anexos maliciosos diretos como abordado anteriormente, entretanto, era entregue um link legítimo de rastreamento do próprio Constant Contact no formato https[:]//r20.rs6.net/tn.jsp?f= (hospedado no IP 208.75.122.11). Assim, por ter sido enviado por uma conta da empresa de confiança contribuiu para o ataque ser bem sucedido.

---

**`END OF DOCUMENT // AA21-148A`**
