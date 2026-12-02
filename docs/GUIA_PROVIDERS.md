# CopyTo GUI — Onde guardar suas cópias

Guia para escolher o serviço (provider) onde o CopyTo vai guardar as cópias das suas pastas. Explica cada opção que o programa conhece, quanto custa, se é rápida e para quem serve.

> Preços consultados nos sites oficiais em **02/12/2026**. Eles mudam com frequência: confira no site antes de assinar.

---

## Resumo rápido

| Serviço | Grátis | Preço do espaço pago | Velocidade com o CopyTo | Melhor para |
|---|---|---|---|---|
| **Google Drive** | 15 GB | Planos Google One (preço em R$ no site) | Média. Fica lenta com muitos arquivos pequenos | Quem já usa conta Google e tem pouca coisa para guardar |
| **OneDrive** | 5 GB | 100 GB por R$ 12,00/mês ou R$ 119,00/ano | Média | Quem já assina o Microsoft 365 |
| **Dropbox** | 2 GB | 2 TB por US$ 9,99/mês (Plus) | Boa | Quem já usa Dropbox no dia a dia |
| **IDrive e2** | 10 GB para testar | US$ 6 por TB/mês, ou US$ 59,50 por TB/ano | **Rápida** | Backup de muitos arquivos pelo menor preço |
| **Backblaze B2** | 10 GB sempre grátis | US$ 6,95 por TB/mês | **Rápida** | Backup confiável, pagando só o que usa |
| **Pasta local** | Grátis | Custo do HD externo | Muito rápida | Ter uma cópia em casa, sem internet |
| **Celular** | Grátis | Espaço livre do celular | Depende do Wi-Fi | Cópia extra sem gastar nada |

**Em uma frase:** se você só quer guardar poucos arquivos e já tem conta Google ou Microsoft, use o Google Drive ou o OneDrive. Se quer fazer backup de verdade de muitas pastas, **o IDrive e2 e o Backblaze B2 costumam ser mais rápidos e mais baratos**.

---

## Por que existem opções mais rápidas que o Google Drive e o OneDrive?

O Google Drive e o OneDrive foram feitos para pessoas abrirem e compartilharem documentos. Eles limitam quantos pedidos um programa pode fazer por minuto. Quando você copia milhares de arquivos pequenos (fotos, documentos, código), o serviço manda o programa **esperar**. É por isso que o CopyTo às vezes mostra o aviso **"Limite temporário do Google Drive"**.

O Google também tem um limite de **750 GB de envio por dia** por conta. Quem passa disso fica 24 horas sem poder enviar.

O **IDrive e2** e o **Backblaze B2** são outro tipo de serviço, chamado **armazenamento de objetos** (ou "compatível com S3"). Eles foram feitos para backups e para guardar grandes volumes. Na prática:

- aceitam vários envios ao mesmo tempo, sem mandar esperar;
- cobram por **espaço usado**, não por plano fechado;
- 1 TB custa cerca de **US$ 6 a 7 por mês**, menos que a maioria dos planos de 1 a 2 TB;
- baixar seus arquivos de volta é grátis até 3 vezes o que você guarda por mês.

A diferença é que eles **não têm aplicativo para ver os arquivos** como o Google Drive. Você vê e restaura as cópias pelo próprio CopyTo ou pelo painel do site.

---

## Cada serviço em detalhe

### Google Drive (`gdriver`)

- **Site:** <https://drive.google.com>
- **Criar conta:** <https://accounts.google.com/signup>
- **Grátis:** 15 GB, divididos com o Gmail e o Google Fotos.
- **Pago:** planos do Google One. Veja os preços atuais em <https://one.google.com/about/plans?hl=pt-BR>.
- **Velocidade:** boa para poucos arquivos grandes. Com muitos arquivos pequenos, o Google limita o ritmo e a cópia fica lenta. Limite de 750 GB enviados por dia.
- **Como conectar no CopyTo:** o programa abre o navegador, você entra na conta Google e autoriza.
- **Para quem serve:** quem já tem conta Google e quer começar sem pagar nada.

### OneDrive (`onedrive`)

- **Site:** <https://onedrive.live.com>
- **Criar conta:** <https://signup.live.com>
- **Grátis:** 5 GB.
- **Pago:** Microsoft 365 Básico, com 100 GB, por R$ 12,00/mês ou R$ 119,00/ano. O Microsoft 365 Personal tem 1 TB e inclui Word, Excel e outros programas (R$ 349,00 no primeiro ano, em promoção). Planos em <https://www.microsoft.com/pt-br/microsoft-365/onedrive/compare-onedrive-plans-b>.
- **Velocidade:** parecida com a do Google Drive. Também limita quem envia muitos arquivos de uma vez.
- **Como conectar no CopyTo:** o programa abre o navegador, você entra na conta Microsoft e autoriza.
- **Para quem serve:** quem já paga o Microsoft 365 e tem 1 TB parado.

### Dropbox (`dropbox`)

- **Site:** <https://www.dropbox.com>
- **Criar conta:** <https://www.dropbox.com/register>
- **Grátis:** 2 GB (plano Basic).
- **Pago:** Plus, com 2 TB para uma pessoa, por US$ 9,99/mês. Planos em <https://www.dropbox.com/plans/storage>.
- **Velocidade:** boa, e lida melhor com muitos arquivos do que o Google Drive.
- **Como conectar no CopyTo:** o programa abre o navegador, você entra na conta Dropbox e autoriza.
- **Para quem serve:** quem já usa o Dropbox. O espaço grátis é pequeno demais para backup.

### IDrive e2 (`idrive_e2`)

- **Site:** <https://www.idrive.com/e2/>
- **Criar conta e ver preços:** <https://www.idrive.com/e2/pricing>
- **Grátis:** 10 GB para testar.
- **Pago:** US$ 6 por TB por mês. Atenção: a cobrança mínima é de 1 TB, mesmo que você use menos. No plano anual, 1 TB sai por US$ 59,50 por ano (e o site costuma dar 50% de desconto no primeiro ano).
- **Baixar de volta:** grátis até 3 vezes o espaço que você usa.
- **Velocidade:** rápida. Não manda o programa esperar entre um arquivo e outro.
- **Para quem serve:** quem tem de algumas centenas de GB até vários TB e quer o menor preço por TB.

**Antes de conectar, no painel do IDrive e2** (<https://app.idrivee2.com>):

1. Em **Regions**, ative uma região (escolha a mais perto de você, por exemplo nos EUA).
2. Em **Buckets**, crie um bucket chamado **`copyto`**, nessa região. O CopyTo guarda as cópias dentro dele.
3. Em **Access Keys**, clique em **Create Access Key**, dê acesso à região escolhida e copie as duas chaves. A chave secreta só aparece **uma vez**: guarde-a em lugar seguro.

**O que o CopyTo vai perguntar:**

| O CopyTo pergunta | Onde encontrar no site | Exemplo |
|---|---|---|
| **Endpoint** | Em **Regions**, ao lado da região ativada | `s3.us-southeast-1.idrivee2.com` |
| **Código da Região** | Em **Regions**, o código da região | `us-southeast-1` |
| **ID da chave de acesso** | Em **Access Keys**, ao criar a chave (**Access Key ID**) | `AbC123dEf456GhI789` |
| **Chave de acesso secreta** | Na mesma tela, logo após criar a chave (**Secret Access Key**). Não aparece de novo | (texto longo, não aparece na tela ao digitar) |

### Backblaze B2 (`backblaze_b2`)

- **Site:** <https://www.backblaze.com/cloud-storage>
- **Criar conta e ver preços:** <https://www.backblaze.com/cloud-storage/pricing>
- **Grátis:** os primeiros 10 GB são sempre grátis.
- **Pago:** US$ 6,95 por TB por mês, cobrado só pelo que você usa. Sem cobrança mínima.
- **Baixar de volta:** grátis até 3 vezes o espaço que você usa por mês.
- **Velocidade:** rápida, parecida com a do IDrive e2.
- **Para quem serve:** quem guarda menos de 1 TB e quer pagar centavos, ou quem quer uma empresa conhecida pela confiabilidade em backup.

**Antes de conectar, no painel da Backblaze** (<https://secure.backblaze.com/b2_buckets.htm>):

1. Em **Buckets**, clique em **Create a Bucket**. Dê um nome único (por exemplo `copyto-seunome`) e deixe como **Private**.
2. Em **Application Keys**, clique em **Add a New Application Key**. Dê acesso ao bucket que você criou e clique em **Create New Key**.
3. Copie o **keyID** e a **applicationKey**. A applicationKey só aparece **uma vez**: guarde-a em lugar seguro.

**O que o CopyTo vai perguntar:**

| O CopyTo pergunta | Onde encontrar no site | Exemplo |
|---|---|---|
| **Endpoint** | Em **Buckets**, nos dados do bucket (campo **Endpoint**). Pode colar com ou sem `https://` | `s3.us-east-005.backblazeb2.com` |
| **Região** | Não precisa digitar: o CopyTo tira do endpoint. Só pergunta se não conseguir | `us-east-005` |
| **Bucket** | O nome que você deu ao criar o bucket. Ele já precisa existir | `copyto-seunome` |
| **Key ID** | Em **Application Keys**, ao criar a chave (**keyID**) | `0051a2b3c4d5e6f0000000001` |
| **Application Key** | Na mesma tela, logo após criar a chave (**applicationKey**). Não aparece de novo | (texto longo, não aparece na tela ao digitar) |

### Pasta local (`local`)

- **Onde:** um HD externo, um pen drive ou outra pasta do computador.
- **Custo:** só o do disco.
- **Velocidade:** a mais rápida de todas, porque não usa a internet.
- **O que o CopyTo vai perguntar:** só a **pasta** onde guardar as cópias (por exemplo `/media/seunome/HD_Externo/CopyTo` no Linux ou `D:\CopyTo` no Windows). Se a pasta não existir, ele oferece criar.
- **Para quem serve:** ter uma cópia em casa. Não protege contra roubo, incêndio ou queda de raio, então o ideal é ter também uma cópia na nuvem.

### Celular (`celular`)

- **Onde:** o armazenamento interno de um celular Android, pela rede Wi-Fi de casa.
- **Custo:** grátis, usa o espaço livre do celular.
- **Velocidade:** depende do Wi-Fi.
- **Como conectar:** veja a seção "Guardar as cópias no celular" do manual do usuário.
- **O que o CopyTo vai perguntar:** o **IP do celular**, a **porta** do servidor, o **usuário** e a **senha**. Todos aparecem na tela do Termux depois que você roda o comando de instalação no celular.
- **Para quem serve:** quem quer uma cópia extra sem pagar nada.

---

## Qual escolher?

| Sua situação | Sugestão |
|---|---|
| Tenho poucos arquivos e não quero pagar | **Google Drive** (15 GB) ou **Backblaze B2** (10 GB) |
| Já pago o Microsoft 365 | **OneDrive**, você já tem 1 TB |
| Tenho centenas de GB ou mais e quero o mais barato | **IDrive e2** |
| Quero pagar só pelo que uso, sem mínimo | **Backblaze B2** |
| As cópias no Google Drive estão lentas ou dando "limite temporário" | Troque para **IDrive e2** ou **Backblaze B2** |
| Quero a melhor proteção | Use **dois lugares**: uma **pasta local** (HD externo) e um serviço na nuvem |

> **Dica:** a regra mais usada para backup é ter **3 cópias**, em **2 lugares diferentes**, sendo **1 fora de casa**. Com o CopyTo, você pode ter uma conexão `local` e uma na nuvem e sincronizar as duas.

---

## Sobre os preços em dólar

O IDrive e2, o Backblaze B2 e o Dropbox cobram em **dólar**, no cartão de crédito internacional. A fatura vem em reais, com a cotação do dia e o IOF. Mesmo assim, para backup de mais de algumas centenas de GB, eles costumam sair mais baratos que os planos em reais.

---

## Cuidados

- As **chaves de acesso** do IDrive e2 e do Backblaze B2 dão acesso total aos seus arquivos. Não as envie para ninguém e não as guarde em pastas compartilhadas.
- Antes de assinar, confira os preços no site: eles mudam, e promoções do primeiro ano costumam acabar na renovação.

---

## Fontes (consultadas em 02/12/2026)

- Backblaze B2, preços: <https://www.backblaze.com/cloud-storage/pricing>
- IDrive e2, preços: <https://www.idrive.com/e2/pricing> e <https://www.idrive.com/s3-storage-e2/faq-pricing>
- Google One, planos: <https://one.google.com/about/plans?hl=pt-BR>
- Google Drive, limites de uso: <https://developers.google.com/workspace/drive/api/guides/quotas>
- OneDrive, planos no Brasil: <https://www.microsoft.com/pt-br/microsoft-365/onedrive/compare-onedrive-plans-b>
- Dropbox, planos: <https://www.dropbox.com/plans/storage> e <https://help.dropbox.com/plans/dropbox-basic-faq>
