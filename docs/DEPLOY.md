# Deploy e build

Resumo no [README](../README.md).

## Deploy no Railway

O repositório inclui um [`Dockerfile`](../Dockerfile) com build em Node.js e servidor estático Caddy, além da configuração [`railway.json`](../railway.json). O container final contém os arquivos gerados em `web/dist/` e escuta na variável `PORT` fornecida pelo Railway (8080 por padrão).

1. Conecte este repositório ao serviço, usando a branch `main`.
2. Mantenha **Root Directory** na raiz do repositório (`/`), pois o build também precisa de `data/`. Usar apenas `/web` exclui esses dados.
3. Deixe **Build Command** e **Start Command** sem substituições manuais. A configuração usa o Dockerfile para construir e iniciar o site.
4. Para a única tabela atual (T21, verificada no PSO), **não é mais necessário configurar `PERMITIR_NAO_CONFERIDO=1`**. Se essa variável já existir, remova-a para manter o bloqueio de futuras tabelas não conferidas. A liberação do build não transforma o site em ferramenta clínica.
5. Faça um novo deploy com o commit mais recente e gere o domínio público em **Networking**.

O build continua bloqueado quando houver alguma tabela pendente sem registro rastreável de conferência. O aviso educacional da calculadora permanece mesmo com a T21 conferida.

Para testar o mesmo container localmente, a partir da raiz:

```bash
docker build -t genetica-na-gestacao .
docker run --rm -p 8080:8080 genetica-na-gestacao
```

Abra http://localhost:8080. As rotas são servidas como páginas estáticas independentes, incluindo URLs acessadas diretamente, como `/sindromes/down/`.

## Build de demonstração

A tabela T21 agora tem verificação documentada e o **build padrão de produção pode rodar sem exceções**. Se outras tabelas não conferidas forem adicionadas, a proteção continua ativa. Só para desenvolvimento e revisão de tabelas futuras, é possível permitir um build de demonstração:

```bash
PERMITIR_NAO_CONFERIDO=1 npm run build
npm run preview -- --port 4340
```

No PowerShell:

```powershell
$env:PERMITIR_NAO_CONFERIDO = "1"
npm.cmd run build
npm.cmd run preview -- --port 4340
```

Essa variável **não valida os dados** e não remove os avisos da interface. Para voltar à validação padrão no PowerShell, execute `Remove-Item Env:PERMITIR_NAO_CONFERIDO`.

## Atualizar uma tabela de dados

Para atualizar uma tabela:

1. Compare todos os valores com uma fonte institucional rastreável ou a publicação original e confira a população e o momento da estimativa.
2. Registre fonte, URL, data, escopo e número de linhas no campo `verificacao`, distinguindo fonte original de reprodução institucional.
3. Altere `conferido` para `true` somente após a comparação integral; inclua um teste de regressão independente.
4. Execute as verificações e revise a explicação mostrada na interface.
