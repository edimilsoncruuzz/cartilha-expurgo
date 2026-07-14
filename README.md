# Cartilha de Desinfecção de Materiais — Expurgo (GBAPH/CBMPE)

Guia de consulta rápida, otimizado para celular, sobre limpeza e desinfecção de
materiais no expurgo do **Grupamento de Bombeiros de Atendimento Pré-Hospitalar
(GBAPH)** do **Corpo de Bombeiros Militar de Pernambuco (CBMPE)**.

É uma página única e autossuficiente (fotos, ícones e brasões embutidos no
próprio arquivo). Traz busca rápida, seções recolhíveis, referência de diluições
e tempos, fotos reais das etapas e um botão flutuante de acesso rápido ao
procedimento de acidente com material biológico.

## Arquivos deste repositório

- **`index.html`** — a cartilha. **É a página do site e é para onde o QR-Code deve apontar.**
- **`mural-a3.html`** — fluxograma de parede para impressão. Abra no navegador e use o botão **"Imprimir / Salvar PDF (A3)"**. (Não é feito para leitura em celular; é um material de impressão.)
- **`README.md`** — este arquivo.

---

## Como publicar no GitHub Pages (pelo navegador, sem instalar nada)

1. Crie uma conta gratuita em **github.com** (caso ainda não tenha) e faça login.
2. No canto superior direito, clique em **"+" → "New repository"**.
3. Em **Repository name**, use um nome sem espaços e sem acentos, por exemplo `expurgo-gbaph`. Marque a opção **Public** e clique em **Create repository**.
4. Na tela do repositório recém-criado, clique em **"uploading an existing file"** (ou na aba **Add file → Upload files**).
5. **Arraste os arquivos** `index.html`, `mural-a3.html` e `README.md` para a área de upload. Depois clique em **Commit changes**.
6. No topo do repositório, abra a aba **Settings**.
7. No menu à esquerda, clique em **Pages**.
8. Em **Build and deployment → Source**, escolha **Deploy from a branch**. Em **Branch**, selecione **`main`** e a pasta **`/ (root)`**. Clique em **Save**.
9. Aguarde de 1 a 2 minutos e atualize a página. O endereço do site aparecerá no topo, no formato:

   ```
   https://SEU-USUARIO.github.io/expurgo-gbaph/
   ```

10. Abra essa URL no navegador (de preferência no celular) para testar — deve abrir a cartilha.

> Não é necessária nenhuma configuração extra: a página é estática e autossuficiente.

---

## QR-Code

O QR-Code do mural deve apontar para a **URL da cartilha** obtida no passo 9
(por exemplo, `https://SEU-USUARIO.github.io/expurgo-gbaph/`).

Recomendações:
- **Fixe a URL antes de imprimir o mural.** Se o repositório for renomeado ou o
  arquivo mudar de lugar depois, o QR impresso deixa de funcionar e o mural
  precisa ser reimpresso.
- Como a cartilha abre por dados móveis (4G/5G) ou pelo Wi-Fi da unidade, a
  hospedagem pública (GitHub Pages) é adequada para o QR ser lido por qualquer
  celular.

---

## Como atualizar a cartilha depois de publicada

1. No repositório, abra o arquivo `index.html`.
2. Clique no ícone de lápis (**Edit**), faça a alteração e clique em **Commit changes**
   (ou envie um novo `index.html` por **Add file → Upload files**, substituindo o
   anterior).
3. O GitHub Pages atualiza sozinho em cerca de 1 minuto. **A URL não muda**, então
   o QR-Code já impresso continua válido.

---

## Base técnica

Baseado no material de biossegurança do GBAPH/CBMPE (Cap. 6 — Limpeza e
desinfecção de materiais e superfícies).
