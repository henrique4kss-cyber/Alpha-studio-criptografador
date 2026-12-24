# Alpha Studio — Criptografador Universal de Arquivos

Proteja qualquer arquivo com senha, direto no navegador. Imagens, documentos, vídeos, áudios, projetos — o arquivo é processado **localmente**, sem envio para servidores.

![Tela do Alpha Studio Criptografador](exemplo.jpg)

### 👉 [Usar agora: henrique4kss-cyber.github.io/Alpha-studio-criptografador](https://henrique4kss-cyber.github.io/Alpha-studio-criptografador/)

## Como usar

**Criptografar**
1. Abra a [página do Alpha Studio](https://henrique4kss-cyber.github.io/Alpha-studio-criptografador/) ou o arquivo `index.html`.
2. Escolha o arquivo original, de qualquer formato.
3. Defina uma senha (mínimo de 8 caracteres) e confirme.
4. Clique em **Criptografar e baixar .alpha**. O arquivo protegido é baixado no formato `.alpha`.

**Descriptografar**
1. Abra a aba **Descriptografar**.
2. Escolha o arquivo `.alpha`.
3. Digite a senha usada na criptografia.
4. Clique em **Descriptografar e recuperar original**. O arquivo volta com o nome e o tipo originais.

## Segurança

- **AES-256-GCM** autenticado para o conteúdo do arquivo.
- Chave derivada da senha com **PBKDF2-HMAC-SHA-256, 600.000 iterações**.
- **Salt aleatório de 16 bytes** e **IV aleatório de 12 bytes** a cada arquivo, gerados com `crypto.getRandomValues`.
- Tudo roda no navegador via Web Crypto API. **Nenhum upload é feito** — o arquivo nunca sai do seu dispositivo.
- O formato `.alpha` (versão 2) guarda conteúdo e metadados — nome e tipo do arquivo original — cifrados juntos, com o cabeçalho autenticado: adulterar qualquer byte faz a descriptografia falhar. Arquivos `.alpha` da versão 1 continuam podendo ser abertos.

## Avisos importantes

- **Sem a senha, os dados não podem ser recuperados.** Não existe porta dos fundos nem recuperação. Mantenha uma cópia de segurança do arquivo original e guarde a senha em local seguro.
- Senha curta ou óbvia enfraquece qualquer criptografia: prefira uma frase longa e única.
- Arquivos muito grandes podem exceder a memória disponível, pois esta versão processa cada arquivo em memória.

## Rodando localmente

É um único arquivo HTML, sem dependências e sem build. Baixe o `index.html` e abra no navegador — funciona offline.

---

Alpha Studio · Processamento local · Sem envio para servidores
