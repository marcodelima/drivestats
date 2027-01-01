# 🚗 DriveStats

Gestão de veículos direto no navegador: abastecimentos, manutenções, despesas, lembretes e custos por km, para carros e motos, a combustão ou elétricos.

**▶ Acesse:** https://marcodelima.github.io/drivestats/

## O que dá para fazer

- **Botão +** para lançar abastecimento, manutenção, despesa, odômetro ou lembrete.
- **Ler cupom por foto** no abastecimento: a leitura é feita no próprio aparelho e deve ser conferida antes de salvar.
- **Lembretes** por quilometragem, data ou os dois, junto com o plano preventivo, do mais urgente ao menos urgente.
- **Histórico** em linha do tempo.
- **Análises** com gráficos de consumo e gastos.
- **Carro de trabalho** (aplicativo ou frete): libera os lançamentos de Receita e Percurso e mostra o saldo.
- **Postos, Oficina e Locais** para consultar os seus registros.
- **Importação e exportação** de dados em planilha.
- Tema escuro, com layout para celular e computador.

## Como usar

1. Abra o link no navegador. O Chrome e o Edge são os indicados para vincular o arquivo de dados.
2. Na tela inicial, toque em **Começar do zero**, selecione o seu arquivo `drivestats_db.txt` ou veja a demonstração.
3. Sem um TXT vinculado, os dados ficam salvos no navegador. Cadastre o seu veículo e faça os lançamentos pelo botão **+**.
4. Use **Baixar TXT** de vez em quando para guardar uma cópia de segurança.

Para usar o aplicativo com um carro de trabalho, escolha **Aplicativo** ou **Frete** no campo **Finalidade do veículo**.

## Seus dados

- No iPhone e em navegadores sem acesso direto a arquivos, o TXT é importado e os dados passam a ser salvos no navegador.
- Antes de uma importação substituir os seus dados, o aplicativo pede confirmação e baixa uma cópia.
- Não há cadastro nem servidor próprio do DriveStats. Os dados ficam no seu navegador e no arquivo TXT que você escolher.
- O arquivo TXT pode ficar em uma pasta sincronizada, como a do Google Drive.
- Ao usar a função de localização, as coordenadas são enviadas ao [Nominatim (OpenStreetMap)](https://nominatim.openstreetmap.org) para obter o endereço.
- **Nunca envie o seu `drivestats_db.txt` para este repositório.**

## Tecnologia

Um único arquivo `index.html`, em JavaScript puro, com [Tailwind CSS](https://tailwindcss.com), [Chart.js](https://www.chartjs.org), [idb-keyval](https://github.com/jakearchibald/idb-keyval) e [Font Awesome](https://fontawesome.com) incorporados.

## Licença

Código do DriveStats sob a [licença MIT](LICENSE). As bibliotecas incorporadas mantêm as suas próprias licenças.
