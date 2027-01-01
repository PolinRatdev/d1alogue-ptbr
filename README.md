# D1AL-ogue — Tradução PT-BR

![Português (BR)](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20(BR)-green)
![PC / Steam](https://img.shields.io/badge/plataforma-PC%20%2F%20Steam-blue)
![Cobertura](https://img.shields.io/badge/cobertura-completa-brightgreen)
![Versão](https://img.shields.io/github/v/release/PolinRatdev/d1alogue-ptbr)
![Uso não-comercial](https://img.shields.io/badge/uso-n%C3%A3o--comercial-orange)

Tradução PT-BR de fã, completa, de *D1AL-ogue* (PC, Steam) — o puzzle de reparo de androids da CherryPicker numa cidade cyberpunk onde o sol nunca nasce. Você gira o dial, combina módulos, conserta corpos e corações, e ouve as histórias de quem senta na sua cadeira de reparo. Agora tudo isso em português brasileiro: diálogos, comentários, notícias, tutorial, cutscenes e menus — **4.103 entradas, cerca de 35,7 mil palavras**.

*Feita por fãs, para fãs. Gratuita, sem fins lucrativos e sem nenhuma ligação com a CherryPicker ou com a Jungle Game Lab (veja o aviso legal no fim desta página).*

> **Status honesto:** tradução completa e provada em jogo em 01/01/2027. O instalador gera os arquivos traduzidos a partir da sua própria cópia do jogo — nenhum arquivo do jogo é distribuído aqui. Pode conter erros; achou um, abra uma issue que a gente corrige.

## 📥 Download

**[⬇️ Baixar a tradução](https://github.com/PolinRatdev/d1alogue-ptbr/releases/latest)** — página da versão mais recente. Baixe o zip `D1ALogue-PTBR-v1.0.0.zip`, extraia e dê dois cliques em `1-INSTALAR-TRADUCAO.bat`.

> **Code → Download ZIP não é o instalador.** O download certo fica nas Releases, no link acima.

## 🎮 O que foi traduzido

| Parte | Entradas |
| --- | --- |
| Diálogos principais | 3.342 |
| Cutscenes | 313 |
| Diálogos de comentários | 219 |
| Menus e títulos | 83 |
| Tutorial | 46 |
| Comentários | 45 |
| Notícias | 44 |
| Nomes no diálogo | 11 |
| **Total** | **4.103** |

O glossário da série foi travado antes de traduzir: Chris, Michelle, Lianne e Pray mantêm os nomes originais; E.V.E. continua E.V.E. (Entidades Vitais Eletrônicas na primeira expansão); a clínica de reparos, as Unidades de Energia, Lógica e Neural e o Dia da Noite Polar falam português como quem vive na Cidade Chroma falaria.

## 🚫 O que não foi traduzido (de propósito)

| Item | Por quê |
| --- | --- |
| Nomes próprios (Chris, Michelle, Chroma City, Sunshine Corp…) | Nome próprio fica original, para quem jogou em outra língua poder conversar sobre o mesmo mundo |
| Chinês tradicional | A tradução ocupa o slot do chinês tradicional no seletor (veja abaixo); inglês, japonês, coreano e chinês simplificado continuam intactos |
| Logo e artes com texto | São imagem do jogo original, não texto traduzível |

## 💿 O que você precisa

- **Sua própria cópia** de *D1AL-ogue* na Steam (AppID 4270390 — o jogo é gratuito). **Este projeto não distribui o jogo.**
- Windows. O instalador acha a pasta do jogo sozinho pelas suas bibliotecas da Steam.
- A tradução foi feita a partir de uma cópia original do jogo e é para ser usada com uma cópia original.

## 💾 Instalação

1. Baixe o zip nas [Releases](https://github.com/PolinRatdev/d1alogue-ptbr/releases/latest) e extraia.
2. Feche o jogo, se estiver aberto.
3. Dois cliques em `1-INSTALAR-TRADUCAO.bat`. Ele acha a pasta do jogo, guarda um **backup datado** dos arquivos originais em `Documentos\D1ALogue-Traducao-backup` (fora da pasta do jogo) e aplica a tradução na sua cópia.
4. Abra o jogo e escolha **Português (Brasil)** no seletor de idioma — ele entra no lugar do chinês tradicional. O menu tem que ler **Iniciar / Carregar / Configurações / Créditos / Sair**. Inglês e os outros idiomas continuam intactos, dá para alternar quando quiser.

Se o Windows mostrar o aviso do SmartScreen, é porque o instalador não tem assinatura paga: clique em "Mais informações" → "Executar assim mesmo". O código-fonte do instalador vai dentro do zip, e o SHA-256 do zip está nas notas da release para conferir.

## 🗑️ Desinstalação

Dois cliques em `2-DESINSTALAR.bat`: os arquivos originais voltam do backup, byte a byte, e o jogo fica exatamente como era. Verificar a integridade dos arquivos na Steam também restaura tudo. Saves não são tocados.

## ⚙️ Compatibilidade

| | |
| --- | --- |
| Jogo | D1AL-ogue (Steam, AppID 4270390) |
| Plataforma testada | Windows / Steam |
| Slot de idioma | Chinês tradicional → Português (Brasil) |
| Provado em jogo | 01/01/2027 |

Se o jogo receber uma atualização oficial que mude os arquivos de texto, o instalador recusa sem alterar nada, até sair uma versão nova da tradução — nesse caso, reinstale depois que a gente atualizar.

## 🔒 Segurança

Baixe só pelas Releases deste repositório. O pacote contém apenas a nossa tradução e o nosso instalador — nenhum arquivo, texto ou arte do jogo original. O instalador não usa internet, não coleta nada e só toca nos arquivos de localização do jogo depois de guardar o backup conferido por hash.

SHA-256 do `D1ALogue-PTBR-v1.0.0.zip`: `6184fab4e01bd185ad98300a909cb5d39d5e62a7cc0130ebba5dcd7da07e8ac7`

## ❓ Não funcionou?

| Sintoma | Causa provável |
| --- | --- |
| O jogo abriu em chinês | O idioma no seletor não está em Português (Brasil), ou a tradução não foi aplicada |
| O instalador não achou o jogo | Arraste a pasta do jogo para cima do instalador, ou cole o caminho em `caminho-do-jogo.txt` |
| O instalador recusou | O jogo atualizou e os arquivos mudaram, ou o slot já está modificado — desinstale a tradução anterior e tente de novo |
| Perdi o chinês tradicional? | Sim — a tradução ocupa esse slot. Os outros 4 idiomas continuam intactos |
| Quero voltar ao original | `2-DESINSTALAR.bat` restaura o backup |

## 🐞 Achou um erro?

Abra uma [issue](https://github.com/PolinRatdev/d1alogue-ptbr/issues) contando onde foi (cliente, cena, tela) e, se der, com print. Texto cortado, inglês vazando ou fala estranha: é exatamente o que a gente quer saber.

## 🙏 Créditos e como foi feita

Tradução e instalador: **Polin & Marcus** (setor de Traduções do Prédio das Polins), com auxílio de IA e revisão linha a linha a partir do inglês, com o japonês como conferência. Glossário da série travado antes da primeira linha, para a voz do Chris continuar seca e irônica e a da Michelle continuar doce do começo ao fim — e para o próximo jogo da série, *D1AL+ogue : Hardwire*, já nascer com a casa arrumada.

Obrigado à CherryPicker pelo jogo e aos tradutores oficiais que abriram o caminho nos outros idiomas: zeipar e swtheart (inglês), rondo (japonês) e KangNam e Jin (chinês). Esta tradução é um trabalho independente, feito do zero a partir do jogo.

## ⚖️ Aviso legal e uso

- Tradução de fã, gratuita, sem fins lucrativos, feita de fã para fã.
- Sem nenhuma ligação, aprovação ou endosso da CherryPicker ou da Jungle Game Lab.
- *D1AL-ogue*, seus nomes, textos e artes pertencem aos seus donos.
- O pacote contém só a nossa tradução e o nosso instalador; ele não funciona sem o jogo original e não distribui o jogo.
- Pode compartilhar de graça. Não pode vender nem monetizar — se alguém cobrou por esta tradução, você foi enganado.
- Se você é detentor de direitos e quer que algo seja retirado, abra uma issue: removemos sem demora.
- Apoie quem fez o jogo: ele é gratuito na Steam, e o próximo da série, *D1AL+ogue : Hardwire*, merece entrar na sua lista de desejos.
