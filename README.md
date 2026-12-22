# Atividade Prática — HTTPS com OpenSSL e Nginx

Servidor web **Nginx** com acesso **HTTPS** usando um certificado **autoassinado** gerado com **OpenSSL**. O OpenSSL roda em um container temporário (Alpine) e o Nginx sobe via **Docker Compose**.

> **Nota sobre o ambiente:** o roteiro da atividade pede **Windows 10/11 + PowerShell + Docker Desktop**, mas ela foi feita em **Linux**:
> - Ubuntu 26.04.1 LTS
> - Docker Engine 29.1.3
> - Docker Compose 2.40.3
>
> Os arquivos do projeto (`Dockerfile`, `docker-compose.yml`, `nginx/default.conf` e `html/index.html`) são os mesmos nos dois sistemas e não mudaram. Só os comandos de terminal precisaram de ajuste. Ao longo do README, cada etapa traz também o comando equivalente para Windows.

### Ajustes necessários por usar Linux

| Item | Windows (roteiro) | Linux (usado) | Motivo |
|---|---|---|---|
| Terminal | PowerShell | bash | O PowerShell não é o shell padrão no Linux |
| Docker | Docker Desktop (backend WSL 2) | Docker Engine nativo | No Linux os containers rodam direto no kernel, sem VM nem WSL |
| Caminho no bind mount | `$((Get-Location).Path)\certs` | `$(pwd)/certs` | Sintaxe diferente do shell e separador de caminho `/` em vez de `\` |
| Criar a pasta `certs` | `New-Item -ItemType Directory -Force -Path .\certs` | `mkdir -p certs` | Comando nativo do bash |
| Listar os certificados | `Get-ChildItem .\certs` | `ls -l certs` | Comando nativo do bash |
| curl | `curl.exe -k ...` | `curl -k ...` | No PowerShell, `curl` é um alias de `Invoke-WebRequest`. No Linux, `curl` já é o curl de verdade |
| `openssl s_client` até o host | `host.docker.internal` funciona direto | Foi preciso acrescentar `--add-host=host.docker.internal:host-gateway` | O Docker Desktop cria esse nome automaticamente, mas o Docker Engine no Linux não |
| Capturas de tela | Ferramenta de captura do Windows | Google Chrome headless renderizando as saídas reais dos comandos | A sessão usa Wayland e não tinha ferramenta de captura de tela instalada |

O resultado final é o mesmo do roteiro: HTTP redirecionando para HTTPS, a página servida em https://localhost:4433 e o certificado autoassinado com SAN `localhost`/`127.0.0.1`.

## Estrutura

```
.
├── docker-compose.yml
├── Dockerfile
├── .gitignore
├── nginx/
│   └── default.conf
├── certs/            # server.crt e server.key (gerados localmente, NÃO versionados)
├── html/
│   └── index.html
└── prints/           # evidências (capturas de tela)
```

## 1. Verificar o Docker

```bash
docker --version
docker compose version
docker run --rm hello-world
```

## 2. Gerar o certificado com OpenSSL

Os arquivos `certs/server.key` e `certs/server.crt` **não estão no repositório**. Para gerá-los de novo, rode na raiz do projeto:

**Linux/macOS (bash):**
```bash
mkdir -p certs
docker run --rm --mount "type=bind,source=$(pwd)/certs,target=/certs" alpine:3.22 sh -c \
  'apk add --no-cache openssl && openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
   -keyout /certs/server.key -out /certs/server.crt \
   -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"'
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path .\certs
docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs" alpine:3.22 sh -c 'apk add --no-cache openssl && openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /certs/server.key -out /certs/server.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"'
```

| Parâmetro | Finalidade |
|---|---|
| `req` | usa o módulo de criação de requisições/certificados |
| `-x509` | gera um certificado X.509 autoassinado em vez de um CSR |
| `-nodes` | não protege a chave com senha (o Nginx sobe sem pedir senha) |
| `-days 365` | validade de 365 dias |
| `-newkey rsa:2048` | cria uma nova chave RSA de 2048 bits |
| `-keyout` / `-out` | caminho da chave privada / do certificado |
| `-subj` | identidade do certificado (Common Name = localhost) |
| `-addext` | extensão SAN com `localhost` e `127.0.0.1` |

### 2.1 Inspecionar o certificado

```bash
docker run --rm --mount "type=bind,source=$(pwd)/certs,target=/certs,readonly" alpine:3.22 sh -c \
  'apk add --no-cache openssl >/dev/null && openssl x509 -in /certs/server.crt -noout -subject -issuer -dates -ext subjectAltName'
```

Saída obtida:
```
subject=CN=localhost
issuer=CN=localhost
notBefore=Dec 22 18:54:57 2026 GMT
notAfter=Dec 22 18:54:57 2027 GMT
X509v3 Subject Alternative Name:
    DNS:localhost, IP Address:127.0.0.1
```

`subject` e `issuer` são iguais, o que confirma que o certificado é autoassinado.

## 3. Configuração do Nginx (`nginx/default.conf`)

- `listen 80` + `return 301 https://$host:4433$request_uri;` redireciona permanentemente todo HTTP para HTTPS na porta 4433 publicada no host.
- `listen 443 ssl` habilita TLS na porta 443 do container.
- `ssl_certificate` / `ssl_certificate_key` apontam para `/etc/nginx/certs/`, onde a pasta `certs` é montada em modo somente leitura.
- `ssl_protocols TLSv1.2 TLSv1.3` aceita apenas TLS moderno.
- `root`, `index` e `try_files $uri $uri/ =404` servem a página estática e devolvem 404 para recursos que não existem.

## 4. Subir o ambiente

```bash
docker compose up -d --build
docker compose ps
docker compose logs nginx
```

## 5. Testes e validação

### 5.1 Navegador
- HTTP: http://localhost:8080 redireciona para HTTPS
- HTTPS: https://localhost:4433 carrega a página, com um aviso de certificado não confiável (esperado)

### 5.2 Redirecionamento HTTP para HTTPS
```bash
curl -I http://localhost:8080
```
```
HTTP/1.1 301 Moved Permanently
Location: https://localhost:4433/
```

### 5.3 HTTPS com curl
```bash
curl -k https://localhost:4433        # Windows: curl.exe -k https://localhost:4433
```
Retorna o HTML da página. O `-k` ignora a validação de confiança e só serve para este laboratório.

### 5.4 Negociação TLS com `openssl s_client`
```bash
# Linux: host.docker.internal precisa ser mapeado com --add-host
docker run --rm --add-host=host.docker.internal:host-gateway alpine:3.22 sh -c \
  'apk add --no-cache openssl >/dev/null && openssl s_client -connect host.docker.internal:4433 -servername localhost </dev/null'
```
Trechos relevantes:
```
verify error:num=18:self-signed certificate
subject=CN=localhost
issuer=CN=localhost
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Verify return code: 18 (self-signed certificate)
```
A conexão é cifrada com TLS 1.3, mas a verificação de confiança falha com o código 18 (autoassinado), como esperado.

### 5.5 Testes extras
- `curl -k https://localhost:4433/naoexiste` retorna **404** (`try_files`).
- `curl -k --tls-max 1.1 https://localhost:4433` falha, porque o TLS 1.0/1.1 está desabilitado.

## 6. Evidências

Capturas geradas com o Google Chrome em modo headless, a partir das saídas reais dos comandos executados contra o container em execução.

| Evidência | Arquivo |
|---|---|
| Aplicação aberta em https://localhost:4433 | `prints/01-https-navegador.png` |
| Redirecionamento HTTP para HTTPS | `prints/02-redirect-http-https.png` |
| Inspeção do certificado com OpenSSL | `prints/03-inspecao-certificado.png` |

## 7. Encerrar o laboratório

```bash
docker compose down
```

## 8. Segurança

- A chave privada `certs/server.key` (e também `server.crt`) está no `.gitignore` e **não** faz parte da entrega. Para recriá-las, veja a seção 2.
- O certificado vale apenas para `localhost`/`127.0.0.1` e não deve proteger serviços públicos.
- O `curl -k` desativa a validação e fica restrito ao laboratório.

---

## 9. Questões

**1. Qual é a diferença entre HTTP e HTTPS?**
O HTTP transmite os dados em texto puro, então qualquer um no caminho da rede pode ler ou alterar o conteúdo. O HTTPS é o HTTP sobre TLS. O TLS cifra a comunicação (confidencialidade), detecta adulterações (integridade) e, por meio do certificado, permite autenticar o servidor. Por padrão o HTTP usa a porta 80 e o HTTPS a 443.

**2. Qual é a função da chave privada e do certificado digital nessa configuração?**
O certificado (`server.crt`) é público. Ele contém a chave pública do servidor e a identidade dele (CN/SAN = localhost), e o Nginx o envia ao cliente no handshake TLS. A chave privada (`server.key`) fica só no servidor. Com ela o servidor prova que é o dono do certificado, assinando os dados do handshake, e os dois lados combinam as chaves de sessão simétricas que cifram o tráfego.

**3. O que significa dizer que um certificado é autoassinado?**
Significa que ele foi assinado pela própria chave privada que ele certifica, sem nenhuma CA envolvida. Por isso o emissor (*issuer*) é igual ao titular (*subject*): `CN=localhost` nos dois campos. Ninguém de fora atestou essa identidade.

**4. Por que o navegador apresenta um alerta ao acessar o servidor, mesmo com HTTPS configurado?**
O navegador só confia em certificados cuja cadeia termina em uma CA raiz do seu repositório de confiança. Um certificado autoassinado não tem essa cadeia, então o navegador não consegue confirmar que o servidor é quem diz ser e mostra o aviso. A conexão continua cifrada. O que falha é a validação de identidade.

**5. Qual é a diferença entre criptografar a comunicação e validar a identidade do servidor?**
Criptografar impede que terceiros leiam ou alterem os dados em trânsito. Validar a identidade garante que você está falando com o servidor legítimo, e não com um impostor. Sem validação, a comunicação pode estar perfeitamente cifrada com um atacante (*man-in-the-middle*). No laboratório temos a criptografia, mas não a identidade confiável.

**6. Qual é o papel de uma Autoridade Certificadora (CA) na cadeia de confiança?**
A CA é um terceiro confiável. Ela verifica que quem pede o certificado controla o domínio ou a organização e assina o certificado com a própria chave. Os sistemas operacionais e navegadores já trazem os certificados raiz das CAs reconhecidas. Na cadeia raiz → intermediária → certificado do servidor, cada elo é assinado pelo anterior, e o cliente valida tudo até chegar a uma raiz em que confia.

**7. Por que a chave privada não deve ser compartilhada ou publicada no Git?**
Quem tem a chave privada pode se passar pelo servidor. Pode montar um servidor falso com o mesmo certificado e fazer *man-in-the-middle*, e em configurações sem *forward secrecy* pode até decifrar tráfego capturado. Publicar no Git é ainda pior, porque o histórico é permanente e replicado: mesmo depois de apagar o arquivo, ele continua nos commits antigos e nos clones. Uma chave exposta tem de ser considerada comprometida, revogada e trocada.
