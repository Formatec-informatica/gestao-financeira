# Gestão Financeira

**Formatec Solução em Informática**

Aplicativo para **Windows** e **Mac** que controla as **entradas** (vendas) e as **saídas** (gastos) do mês, com resumo, filtros,
busca, recibos, relatórios em PDF e planilhas do Excel geradas automaticamente. Tem dois modos, com dados
separados: **🏢 Empresa** e **🏠 Familiar** (as finanças da casa).

**Windows 5.9** (01/01/2027) **e Mac 6.0** (01/01/2027). No Mac, foi corrigida a entrada com o Google no Backup na nuvem: quem usa a 5.8 precisa baixar e instalar a 6.0 por aqui. No Windows, os lembretes abrem no centro da lista com as contas em uma tabela, o programa passa sozinho para o novo dia na virada, e o Guia de uso ganhou o tema Extrato do banco e novos vídeos.

## Download

**Baixe o arquivo do seu sistema.** O instalador do Windows (acima do limite de 100 MB dos arquivos do repositório) e os do Mac ficam na página [Releases](https://github.com/Formatec-informatica/gestao-financeira/releases).

| Arquivo | Sistema |
|---|---|
| [GestaoFinanceira_v5.9.exe](https://github.com/Formatec-informatica/gestao-financeira/releases/download/v5.9/GestaoFinanceira_v5.9.exe) | 🪟 **Windows** 10 ou 11, 64 bits: instala ou atualiza o programa (versão **5.9**) |
| [GestaoFinanceira_v6.0_Mac_ChipApple.pkg](https://github.com/Formatec-informatica/gestao-financeira/releases/download/v6.0/GestaoFinanceira_v6.0_Mac_ChipApple.pkg) | 🍎 **Mac com chip Apple** (M1, M2, M3, M4...), versão **6.0** |
| [GestaoFinanceira_v6.0_Mac_Intel.pkg](https://github.com/Formatec-informatica/gestao-financeira/releases/download/v6.0/GestaoFinanceira_v6.0_Mac_Intel.pkg) | 🍎 **Mac com processador Intel**, versão **6.0** |

> 🍎 **Qual é o meu Mac?** Menu  › **Sobre este Mac**: aparece "Chip Apple M..." (baixe o `_Mac_ChipApple`) ou "Processador Intel" (baixe o `_Mac_Intel`).

O SHA-256 de cada arquivo está em [`versao/SHA256SUMS.txt`](versao/SHA256SUMS.txt).

**🪟 Windows: atualização automática.** O programa procura versão nova ao abrir, baixa, confere e instala sozinho quando estiver livre, sem mexer nos seus dados. Para desligar ou procurar na hora: botão **🔖 Versão** (ou **Ferramentas > 🔄 Sobre e atualizações**).

> Na primeira vez, o Windows pode mostrar o aviso do SmartScreen ("O Windows protegeu o computador"). Clique em
> **Mais informações** e depois em **Executar assim mesmo**.

**🍎 Mac: instalação e aviso de versão nova.** Dois cliques no `.pkg` › **Continuar** › **Instalar** (o Mac pede a senha do computador); o programa vai para a pasta **Aplicativos**. A partir da 1.0.7, quando sai uma versão nova o programa avisa e baixa o instalador: é só clicar em Continuar e Instalar de novo. Os dados não se perdem.

> Se o Mac bloquear o instalador por não ser da App Store: clique com o **botão direito** no `.pkg` › **Abrir** › **Abrir**.

## O que ele faz

**Gestão Financeira**
- 💰 **Entradas e saídas** do mês, com vários produtos ou serviços no mesmo pedido e desconto por item.
- 🧾 **Situação do pedido:** venda finalizada, fiado, boleto ou cartão a prazo, com parcelas, juros e datas.
- 📅 **Abas por dia** (como no Excel), **Dia a dia** e **Gráficos**, com resumo do mês e vendas por forma de pagamento.
- 🎯 **Metas de vendas** do dia e do mês, num letreiro animado.
- 🔎 **Filtros por coluna** e busca em todas as colunas.
- 📒 **Contas a pagar e a receber**, com aviso de clientes devedores.
- 📊 **Visão geral** do mês, **contas fixas** que chegam sozinhas, **orçamento por categoria** e **previsão do mês**.
- 🏦 **Extrato do banco** (OFX, CSV, Excel) e **fatura do cartão** importados, e lançamentos **exportados** em Excel, CSV ou OFX.
- 🌐 **Vários computadores** na mesma rede, na loja ou em casa, cada pessoa com o seu login.
- 🏠 **Para a casa:** saldo de cada conta e carteira, dívidas e financiamentos, despesas para o Imposto de Renda, lista de compras, divisão de despesas, mesada dos filhos e aviso de vencimento no Windows.

**Precificação, Estoque e Cadastro**
- 🏷️ **Precificação** pelo markup, com sugestões de produtos e serviços por área de atuação.
- 📦 **Estoque** que se atualiza sozinho com as vendas e compras, com aviso de estoque baixo.
- 🙋 **Clientes e fornecedores**, com busca do CNPJ na Receita Federal e do endereço pelo CEP.

**Documentos**
- 🧾 **Recibos** e **recibo de entrega** em PDF, com a sua logo e assinatura digital.
- 📄 **Relatórios em PDF** do dia, do mês, do ano, por cliente e por fornecedor, e comparativo entre períodos.
- 🖨️ **Impressão no estilo do Word**: escolha da impressora, páginas, frente e verso, papel, margens e prévia das páginas, nos relatórios, recibos e listas.
- 📊 **Planilhas do Excel** de cada mês, atualizadas a cada lançamento, além de importar e exportar.

## Segurança dos dados

- **Backup automático** do banco ao abrir, a cada 2 minutos (se algo mudou) e ao fechar, guardando os últimos 14 dias.
- ☁️ **Backup na nuvem** (opcional): o backup criptografado vai para o seu Google Drive a cada 1 hora e ao fechar o programa.
- Backup e restauração manuais, para levar os dados a outro computador.
- **Desfazer e refazer** (Ctrl+Z / Ctrl+Y), **Histórico de alterações** e aba **Excluídos** para restaurar o que foi apagado.
- Ao atualizar ou desinstalar, os dados **não são apagados**.
- 🔐 **Dados e backups criptografados** (desde a 2.9): para abrir um backup em outro computador, o programa pede a **chave dos dados**, que o administrador vê em ⚙️ Ferramentas › 🔑 Chave dos dados. Guarde-a fora do computador.
- 🔑 **Senha forte** e bloqueio depois de 5 senhas erradas; na rede, a conexão é criptografada e o login é conferido pelo computador principal.
- 🛡️ Os seus lançamentos e cadastros não são enviados para a Formatec. Para a ativação pelo e-mail, vão só o e-mail da licença, o código e o nome do computador. Veja ⚙️ Ferramentas › 🛡️ Privacidade e LGPD e a [política de privacidade](https://headless-kjmuugifkwg-formatecinformatica-1413.wix-site-host.com/privacidade.html).

## Idiomas e tema

Português, inglês e espanhol, com tema claro ☀️ e escuro 🌙.

## Contato e suporte

- 🌐 Site: [www.formatecsinformatica.com.br](https://www.formatecsinformatica.com.br)
- 💬 WhatsApp (suporte): [(82) 99984-0942](https://wa.me/5582999840942)
- 📷 Instagram: [@formatec.si](https://www.instagram.com/formatec.si)
- ▶️ YouTube: [@formatec-si](https://www.youtube.com/@formatec-si)

---

© Formatec Solução em Informática. Todos os direitos reservados.
