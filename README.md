# Ptolomeu — portal de gestão de pessoas

Protótipo web com telas de gestão de equipe, avaliação de colaboradores e relatórios consolidados. A aplicação usa armazenamento local do navegador.

Para explorar os fluxos, utilize dados fictícios. O estado salvo no navegador é específico de cada dispositivo.

## Executar localmente

Na raiz do projeto, inicie um servidor estático com Python 3:

```sh
python -m http.server 8000
```

Abra http://localhost:8000 no navegador.

## Publicação na Vercel

Importe o repositório, use a raiz como diretório do projeto e selecione o preset **Other**. Deixe o comando de build vazio e use `.` como diretório de saída. O arquivo de entrada é [index.html](index.html).
