---
draft: false
author: jpcercal@gmail.com
slug: nginx2root-cinco-vulnerabilidades-criticas-no-nginx
title: "NGINX2Root: Cinco Vulnerabilidades Críticas no nginx e o Que Fazer Agora"
date: 2026-12-09T00:00:00+00:00
description: Cinco falhas críticas no nginx, com destaque para a CVE-2026-123007 no HTTP/2, podem permitir execução remota de código sem autenticação, e um bug no kernel Linux pode transformar isso em root. Veja o que os advisories dizem, por que uma regra de WAF não ajuda desta vez e como corrigir o nginx, os contêineres e o kernel.
categories:
  - engineering
tags:
  - security
  - nginx
  - devops
---

Cinco falhas críticas no nginx foram divulgadas em 18 de novembro de 2026. A Xint, uma das equipes que as encontraram, reúne as cinco e um bug no kernel Linux sob o nome “NGINX2Root” ([Xint](https://nginx2root.com)). Todas têm CVSS 9.2 (v4.0), dispensam autenticação e podem levar à execução remota de código. A pior, CVE-2026-123007, existe desde a primeira versão com HTTP/2, em 2015, e foi explorada em laboratório contra um servidor que só entrega arquivos estáticos ([Wiz](https://www.wiz.io/blog/nginx-http2-rce-vulnerabilities)).

**A versão curta:** atualize o nginx para 1.31.11 ou 1.30.9, reinicie o serviço (um reload não basta) e atualize o kernel. Desligar o HTTP/2 ganha tempo, mas cobre só duas das cinco.

## O que é afetado

As cinco são corrigidas em **1.31.9 (mainline) e 1.30.7 (stable)** ([nginx.org](https://nginx.org/en/security_advisories.html)). As versões 1.31.11 e 1.30.9, de hoje, corrigem mais seis CVEs ([changelog](https://nginx.org/en/CHANGES)).

A exposição depende da sua configuração ([Sysdig](https://www.sysdig.com/blog/nginx2root)):

| CVE | Alcançável quando | Desde |
|---|---|---|
| CVE-2026-123007 | HTTP/2 ligado | 1.9.5 |
| CVE-2026-123633 | HTTP/2 ligado, proxy para um backend e `worker_connections` no fim | 1.19.7 |
| CVE-2026-121810 | HTTP/3 ligado e proxy para um backend | 1.25.0 |
| CVE-2026-123634 | Nome do servidor no proxy com variáveis, e uma subrequisição de mirror ou SSI que resolve o mesmo nome | 0.6.18 |
| CVE-2026-113425 | Proxy de e-mail com `proxy on` e `auth_http` | 0.5.33 |

O nginx também vem embutido em outros produtos. Para a CVE-2026-123007 ([F5](https://my.f5.com/manage/s/article/K000163926)):

- **NGINX Plus** foi corrigido nas versões 37.3.0.1 e 37.0.8.1. Da R34 à R36 não há correção.
- **F5 NGINX Ingress Controller** foi corrigido na 5.8.0, e o **Gateway Fabric**, na 2.9.0.
- **ingress-nginx da comunidade** foi arquivado em março de 2026. Ele liga o HTTP/2 por padrão e não receberá correção ([StepSecurity](https://www.stepsecurity.io/blog/cve-2026-123007-nginx-http2-rce)).

## Como a falha principal funciona

**CVE-2026-123007 (controle de fluxo).** No HTTP/2, uma janela de envio limita quanto o servidor pode mandar antes que o cliente libere mais. Quando o cliente cancela uma resposta na fila, o nginx devolve o crédito não usado sem conferir o máximo do protocolo. A checagem do próximo `WINDOW_UPDATE` sofre underflow, e uma cópia de memória posterior recebe um tamanho enorme. O worker passa a ler e escrever fora dos limites. A F5 diz que executar código exige ASLR desligado ou contornado; a Wiz diz que o próprio bug vaza a memória necessária para contorná-lo.

Há um freio prático. O exploit da Rapid7 envia cerca de 128 GB, ou 17 minutos a 1 Gbit/s, e abaixo de uns 300 Mbit/s estoura a hora de vida padrão de uma conexão no nginx ([Rapid7](https://www.rapid7.com/blog/post/ve-cve-2026-123007-critical-nginx-http-2-integer-underflow-leads-to-rce-fixed/)). Isso barra quem tem um link lento, não quem aluga um servidor na nuvem.

**Do worker ao root.** O atacante entra como o worker do nginx, sem privilégios. A Xint encadeou um segundo bug, no código SCTP do kernel desde o Linux 4.15, e saiu de dentro de um contêiner Docker para root no host. Contêineres compartilham o kernel do host, então o contêiner não conteve nada.

## Está sendo explorado?

As fontes divergem. Em 26 de novembro, a CSA de Singapura disse que há relatos de exploração ativa da CVE-2026-123007 ([CSA](https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-168/)). O advisory da F5, atualizado em 2 de dezembro, reconhece os relatos, mas não encontrou evidência técnica confiável de exploração bem-sucedida. Até 9 de dezembro, nenhuma das cinco está no [catálogo KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) da CISA.

Já a prova de conceito da Rapid7 é pública. Assuma exploração ativa.

## Reduza a exposição na borda

**Desta vez, uma regra de WAF não ajuda.** O ataque está nos frames do HTTP/2, não em uma URL, header ou corpo que uma regra reconheça. A Cloudflare diz isso do próprio produto: suas regras de WAF não são relevantes para essas falhas ([Cloudflare](https://blog.cloudflare.com/nginx2root/)). O que ajuda é onde o HTTP/2 termina. Uma CDN ou um balanceador que o encerra e abre a própria conexão com o nginx não repassa os frames do atacante. Veja também [Um WAF Não É um Patch]({{< ref "posts/a-waf-is-not-a-patch/index.md" >}} "Um WAF Não É um Patch").

![Camadas de defesa contra o NGINX2Root: borda, configuração do nginx, binário do nginx (o patch), kernel Linux (o segundo patch), contêiner, monitoramento](defense-layers.pt.svg "Camadas de defesa contra o NGINX2Root. O patch do nginx remove as cinco falhas, e o do kernel remove o caminho até o root.")

Só a terceira das seis camadas remove as falhas do nginx; a quarta fecha o caminho até o root:

1. **Borda:** encerrar HTTP/2 e HTTP/3, travar a origem.
2. **Configuração do nginx:** desligar o que você não usa.
3. **Binário do nginx:** patch e reinício.
4. **Kernel Linux:** patch e reboot, bloquear o SCTP.
5. **Contêiner:** imagem reconstruída, non-root, filesystem somente leitura, filtro de egress.
6. **Monitoramento:** quedas de workers, conexões enormes, processos inesperados.

### Cloudflare como exemplo prático

1. **Coberto em hostnames com proxy:** CVE-2026-123007, CVE-2026-123633 e CVE-2026-121810.
2. **Não coberto:** o bug do proxy de e-mail e, em parte, o do resolver. Registros só de DNS, aplicações no Spectrum e servidores internos ficam sem proteção.
3. **Trave a origem:** use o Cloudflare Tunnel ou um firewall de rede que aceite só as faixas da Cloudflare, e confirme de fora que o IP da origem não responde. Quem aplica o Authenticated Origin Pulls (mTLS) é o próprio nginx, então eu não dependeria só dele (inferência minha).

Com outro provedor, pergunte se ele repassa o TLS sem encerrá-lo ou fala HTTP/2 com o nginx: a Xint avisa que ambos podem manter o servidor vulnerável.

## Se você não pode corrigir hoje

No nginx 1.25.1 ou posterior, use `http2 off;` em cada bloco server. Em qualquer versão, remova o `http2` das linhas `listen`. Faça o reload e teste direto na origem, não pela CDN; o resultado deve ser `1.1`:

```bash
curl -so /dev/null --http2 -w '%{http_version}\n' https://origin.example.com/
```

Isso quebra o gRPC via nginx e deixa três falhas abertas. Para elas, use `http3 off;` e remova os listeners QUIC, aponte o `proxy_pass` para upstreams fixos e restrinja os listeners de e-mail a redes confiáveis. No ingress-nginx, use `use-http2: "false"` e planeje a migração.

## Aplique o patch no nginx e no kernel

**nginx.** Atualize para **1.31.11 ou 1.30.9**. Pacotes de distro mantêm o número antigo; use o tracker do fornecedor ([Debian](https://security-tracker.debian.org/tracker/CVE-2026-123007), [Ubuntu](https://ubuntu.com/security/CVE-2026-123007), [Red Hat](https://access.redhat.com/security/cve/cve-2026-123007)), não o `nginx -v`. Depois reinicie: um reload mantém o binário antigo rodando.

**Docker.** Enquanto escrevo, as tags oficiais mais novas são `nginx:1.31.10` e `nginx:1.30.8`. Elas corrigem as cinco falhas, mas não as seis de hoje. Fixe pelo digest, reconstrua com `docker build --pull --no-cache` e faça o redeploy.

**Kernel.** A [correção do SCTP](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f2540da93a113d3f0a70fd0961e00eb849ce8342) feita pela Xint chegou aos kernels estáveis em 6 de dezembro: 7.3.8, 6.18.67, 6.12.121, 6.6.164 e 6.1.194. Veja se a sua distro já a inclui. Até lá, se não usa SCTP, adicione `install sctp /bin/false` a um arquivo `.conf` em `/etc/modprobe.d/`; um módulo já carregado fica até o reboot.

**Procure sinais.** Nos testes da StepSecurity, `exited on signal 11` no log de erros correspondeu à queda do worker, e `signal 6` apareceu após um exploit bem-sucedido. Um shell iniciado por um worker do nginx indica comprometimento: troque os segredos, inclusive as chaves privadas de TLS, e reconstrua de imagens limpas.

Nunca teste com código de exploit; há “exploits” falsos circulando no GitHub.

Quantas cópias do nginx você roda sem ter instalado?

**Referências:** [nginx.org](https://nginx.org/en/security_advisories.html), [F5](https://my.f5.com/manage/s/article/K000163926), [Xint](https://nginx2root.com), [Wiz](https://www.wiz.io/blog/nginx-http2-rce-vulnerabilities), [Rapid7](https://www.rapid7.com/blog/post/ve-cve-2026-123007-critical-nginx-http-2-integer-underflow-leads-to-rce-fixed/), [Cloudflare](https://blog.cloudflare.com/nginx2root/), [Sysdig](https://www.sysdig.com/blog/nginx2root), [StepSecurity](https://www.stepsecurity.io/blog/cve-2026-123007-nginx-http2-rce), [CSA](https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-168/).
