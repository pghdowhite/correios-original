# Publicar na Netlify

O site sera publicado a partir de `original/` e a consulta CPF sera executada pela Function:

```text
/api/consulta-cpf
```

## Configurar a chave

No painel da Netlify:

1. Abra o site em `Site configuration`.
2. Entre em `Environment variables`.
3. Crie `CPF_API_KEY` com a chave da sua conta no apicpf.com.
4. Deixe a variavel disponivel para `Functions`.
5. Faca um novo deploy.

Nao coloque a chave em `index.html`, JavaScript do navegador, `netlify.toml` ou repositório publico.

## Deploy manual

Na raiz deste projeto:

```powershell
npx netlify-cli deploy --prod --dir original
```

O arquivo `netlify.toml` ja aponta o diretorio das Functions e o diretorio publicado.
