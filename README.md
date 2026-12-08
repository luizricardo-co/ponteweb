# Ponte — downloads

Página pública de downloads do Ponte. Os executáveis ficam em [Releases](https://github.com/luizricardo-co/ponteweb/releases), separados do código-fonte da aplicação.

## Publicar na Vercel

Importe este repositório na Vercel. Use a branch `main`, o diretório raiz `.` e o preset **Other**. O arquivo `vercel.json` configura o site estático, sem instalação de dependências e sem comando de build. Depois da conexão inicial, pushes na `main` atualizam o site.

## Atualizar uma versão

Publique os executáveis em uma release com a tag da versão (exemplo: `v0.3.3`). Atualize `release.js` com os links públicos, tamanhos e hashes SHA-256 dos mesmos arquivos. O catálogo é gerado no projeto Ponte por `node scripts/build-site.mjs --public`.

Não coloque executáveis no Git. Eles devem ser anexados às Releases, junto de `SHA256SUMS.txt`.

## Compatibilidade

Disponível para Mac Apple Silicon, Mac Intel e Linux x64. O Windows x64 é experimental: a interface e a comunicação USB ainda precisam de validação em Windows real. Os aplicativos não têm assinatura de distribuição nem notarização.

O Ponte não inclui jogos ou torrents. Use apenas arquivos que tenha autorização para baixar e instalar.
