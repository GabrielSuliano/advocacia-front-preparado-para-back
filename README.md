# Interface para advocacia

Protótipo de um sistema para escritório de advocacia. Tem páginas de apresentação, login, painel do advogado e telas de clientes e casos.

Foi feito com HTML, CSS e JavaScript. Os dados e a sessão são simulados no navegador com `localStorage`; ainda não há backend integrado. Use apenas dados fictícios.

## Abrir o projeto

Com Python instalado, execute na raiz:

```bash
python -m http.server 8000 --bind 127.0.0.1 --directory advocacia
```

Acesse `http://127.0.0.1:8000/`. Algumas bibliotecas visuais são carregadas por CDN e precisam de internet.

O código da simulação fica em `advocacia/scripts/api-local.js`. As páginas chamam essas funções diretamente; os caminhos de API descritos na documentação interna são sugestões para uma futura integração.

[Arquivos e uso do projeto](advocacia/README.md).
