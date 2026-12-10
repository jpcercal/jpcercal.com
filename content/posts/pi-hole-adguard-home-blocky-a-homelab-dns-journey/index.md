---
draft: false
author: jpcercal@gmail.com
slug: pi-hole-adguard-home-e-blocky-uma-jornada-de-dns-no-homelab
title: "Pi-hole, AdGuard Home e Blocky: uma jornada de DNS no homelab"
date: 2026-12-10T00:00:00+00:00
description: Comecei bloqueando DNS num Raspberry Pi com Pi-hole, passei pelo AdGuard Home e hoje rodo Blocky no meu NAS. O que cada ferramenta faz bem, o que os benchmarks da comunidade realmente dizem e por que um simples arquivo de configuração venceu.
categories:
  - engineering
tags:
  - dns
  - homelab
  - self-hosting
  - devops
  - pihole
  - adguard-home
  - blocky
---

Um bloqueador de anúncios no navegador protege apenas aquele navegador. A smart TV, o console de videogame, a lâmpada IoT que manda dados para o fabricante duas vezes por minuto: nenhum deles aceita extensões. Se você quer que o bloqueio cubra a casa inteira, o lugar para aplicá-lo é o resolver DNS.

Essa é a ideia por trás do bloqueio de DNS em toda a rede. Cada dispositivo da LAN aponta seu DNS para um pequeno serviço que você administra e, quando algo consulta um domínio conhecido de anúncio, rastreador ou malware, o serviço responde com um beco sem saída (`0.0.0.0` ou `NXDOMAIN`, conforme a ferramenta e a configuração) em vez do endereço real. A requisição morre antes de começar, em todos os dispositivos, sem nada instalado em nenhum deles. A ressalva: dispositivos que usam um resolver público fixo no firmware e navegadores ou apps com DNS-over-HTTPS próprio ignoram o seu resolver por completo. Fechar essa brecha é trabalho para o firewall, não para o DNS.

Três nomes dominam a versão self-hosted dessa ideia: Pi-hole, AdGuard Home e Blocky. Já usei os três, nessa ordem, e é isso que essa jornada me ensinou.

## As três ferramentas

**Pi-hole** é a ferramenta que popularizou o bloqueio de DNS em casa. É uma aplicação web completa: um atualizador agendado (gravity) baixa blocklists para um banco SQLite local, uma interface de administração polida mostra estatísticas de consultas, e grupos de clientes aplicam políticas diferentes por dispositivo. A versão 6 (fevereiro de 2025) incorporou o servidor web e a API REST ao processo FTL (adeus lighttpd e PHP), adicionou HTTPS nativo na interface de administração e passou as configurações para um único `pihole.toml`. Listas, grupos e clientes continuam no banco de dados.

**AdGuard Home** é um único binário Go com interface web embutida e DNS criptografado em todas as pontas. Fala DoH, DoT e DoQ tanto com os resolvers upstream quanto com os clientes da LAN, e adiciona regras por cliente e filtros de controle parental diretamente na interface.

**Blocky** é o minimalista dos três. Um proxy DNS em Go configurado inteiramente por YAML: blocklists, upstreams, cache, grupos de clientes, registros DNS locais. Nenhum banco de dados obrigatório, nenhuma interface web. No lugar, você recebe uma pequena API HTTP, métricas Prometheus prontas para uso e upstreams criptografados (DoH, DoT, DoQ). A inspeção de CNAME, que pega rastreadores escondidos atrás de um alias de domínio bloqueado, também está lá, como nas outras duas.

## Minha jornada

Comecei do jeito que muita gente começa: Pi-hole num Raspberry Pi. Um script de instalação, um assistente web, e em uma hora eu tinha gráficos mostrando quanto lixo minha rede andava consultando. Funcionou por anos. O que foi me incomodando aos poucos era onde o estado morava. Minha configuração estava espalhada entre arquivos, um banco de dados e cliques que eu tinha dado na interface. Os backups do Teleporter ajudavam, mas backup não é diff: eu conseguia restaurar o estado, não ler nem revisar. O upstream criptografado também era um puxadinho. O Pi-hole encaminha DNS puro, então DoH significava rodar o cloudflared ou o dnscrypt-proxy ao lado dele, e o modo `proxy-dns` do cloudflared, aquele em que a maioria dos guias se apoiava, foi descontinuado no fim de 2025 e removido das versões novas em fevereiro de 2026.

O AdGuard Home resolveu isso num binário só. DoH embutido, uma interface mais limpa, regras por dispositivo sem ginástica de grupos. Usei satisfeito por um bom tempo. Ele até guarda as configurações num arquivo YAML, mas quem manda nesse arquivo é a aplicação em execução: a interface o reescreve, e edições manuais feitas com o serviço rodando são sobrescritas. O arquivo era uma exportação do estado da aplicação, não a fonte dele. A verdade sobre o meu DNS continuava dentro da aplicação.

O descompasso ficou óbvio quando o resto do meu homelab migrou para o TrueNAS e virou arquivos Compose num repositório git. Todos os outros serviços eram um diff que eu podia revisar. O DNS era o único que eu só conseguia descrever de memória. Foi aí que o Blocky fez sentido, e ele é o meu resolver desde então.

## Configuração como arquivo, sem mistério

Todo o comportamento do Blocky é definido em YAML. No repositório do meu homelab, é um pequeno diretório de arquivos que o Blocky mescla: upstreams, bloqueio, cache, DNS customizado, limites de requisição, um assunto por arquivo. Uma versão enxuta, num arquivo só, da mesma ideia fica assim:

```yaml
upstreams:
  groups:
    default:
      - https://dns.quad9.net/dns-query
      - tcp-tls:one.one.one.one:853
blocking:
  denylists:
    ads:
      - https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
  allowlists:
    ads:
      - /app/allowlist.txt # um domínio por linha
  clientGroupsBlock:
    default:
      - ads
caching:
  prefetching: true
prometheus:
  enable: true
ports:
  dns: 53
  http: 4000
```

O resolver inteiro é versionado, revisável e pesquisável com grep. Uma mudança é um commit. A recuperação é um clone e um `docker compose up`. Se uma configuração não está no arquivo, ela não está configurada; não há estado oculto nem mistério. Isso também barateia a redundância, o que importa mais do que parece: com um único resolver, caixa fora do ar significa internet fora do ar para a casa inteira. Os mesmos arquivos sobem uma segunda instância em outro host, e o Blocky consegue compartilhar cache e estado de bloqueio entre instâncias via Redis.

O trade-off honesto: não há interface para um ajuste rápido de allowlist no meio do jantar. Eu adiciono o domínio ao arquivo de allowlist e disparo um recarregamento com `curl -X POST http://<blocky>:4000/api/lists/refresh`, ou pauso o bloqueio por alguns minutos pela mesma API. Para mim, isso é uma qualidade, não um defeito. Para uma casa que quer resolver com um clique, talvez não seja.

## O que os benchmarks realmente dizem

Argumentos de desempenho sobre essas ferramentas estão por toda parte na internet, e a maioria é ruído: sem metodologia, sem versões, números contraditórios. As medições cuidadosas convergem para uma conclusão entediante. Na escala de uma casa, os três são rápidos, e o seu resolver upstream e a taxa de acerto de cache importam mais que o bloqueador no meio do caminho. A [comparação prática de longo prazo da WunderTech](https://www.wundertech.net/adguard-home-vs-pi-hole-best-ad-blocker/) (atualizada em agosto de 2026) diz sem rodeios: o desempenho do servidor é "praticamente o mesmo" e, com listas idênticas, o bloqueio dá empate.

Em throughput, o [harness reproduzível com dnsperf do projeto ferrous-dns](https://github.com/ferrous-networking/ferrous-dns/blob/main/bench/benchmark-results.md) (julho de 2026) mediu 118k QPS para o AdGuard Home, 85k para o Blocky e 19,5k para o Pi-hole, apenas com cache. Com 1M de regras de bloqueio carregadas, AdGuard Home (111k) e Blocky (98k) ficaram a cerca de 13% um do outro; o Pi-hole ficou de fora desse cenário, porque importar um milhão de regras pelo gravity era lento demais para automatizar. É um benchmark de fornecedor, então desconto os números do próprio produto deles, mas o harness é público. Para ter escala: o tráfego doméstico do teste de bloqueio mais abaixo ficou em cerca de 600k consultas por semana, mais ou menos uma consulta por segundo. Até os 19,5k QPS do Pi-hole estão quatro ordens de grandeza acima disso.

O teste independente mais instrumentado que conheço é o [benchmark de failover de Gino Eising](https://djieno.com/blog/home-dns-failover-obsession/), de setembro de 2026. O AdGuard Home respondeu consultas com cache quente com p50 de 2,04 ms; o Blocky atrás do Unbound levou 11,06 ms com 2,46M de regras regex e curinga carregadas. As duas stacks seguraram o teto de 5k QPS do teste, com uma consulta perdida no AdGuard Home e nenhuma no Blocky. O autor atribui a latência extra do Blocky à avaliação dessas 2,46 milhões de regras a cada consulta, e o post não informa o conjunto de regras do AdGuard Home, então leia como dois setups diferentes, não um confronto direto. De qualquer forma, 11 ms continua imperceptível em casa.

Em eficácia de bloqueio, o [SmartHomePerfected rodou Pi-hole e AdGuard Home por uma semana cada](https://www.smarthomeperfected.com/pi-hole-vs-adguard-home/) no tráfego real de uma casa (cerca de 600k consultas em cada, mesmo upstream Unbound). As listas padrão do AdGuard Home bloquearam 23,2% das consultas contra 12,2% de um Pi-hole deliberadamente conservador, rodando só a lista hosts do StevenBlack. Dois hostnames de log da Roku, muito tagarelas, responderam por 48,7% dos bloqueios do AdGuard Home, o que diz duas coisas: o teste comparou listas mais do que motores, e "porcentagem bloqueada" é uma métrica de vaidade que um único dispositivo barulhento consegue inflar.

Os números de memória publicados variam muito conforme versão, método de medição, tamanho de lista e logging de consultas, então eu não citaria nenhum como verdade absoluta. A ordem com que a maioria dos relatos concorda é: o Blocky é o mais leve, depois o AdGuard Home, depois o Pi-hole (a WunderTech mediu o Pi-hole com cerca de 30 MB a mais que o AdGuard Home), todos irrelevantes em qualquer hardware da classe do Raspberry Pi 4. Meu container do Blocky tem um limite de 512 MB e nunca chega perto.

## Qual se encaixa no seu homelab

A instalação é fácil nos três casos: Pi-hole e AdGuard Home trazem instaladores e assistentes amigáveis; o Blocky é um binário ou container mais um arquivo YAML. Se a sua casa precisa de controle parental e regras por dispositivo numa interface, o AdGuard Home se encaixa melhor. Se você quer a maior comunidade, a documentação mais extensa e estatísticas de longo prazo num painel polido, o Pi-hole ainda merece sua popularidade. E se o seu homelab já é infraestrutura como código e clicar num formulário web para mudar política de DNS te incomoda, o Blocky se encaixa como qualquer outro serviço Compose: configuração no git, métricas no Prometheus.

Nenhum deles vai bloquear mais anúncios do que as listas que você alimentar, e nenhum é gargalo na escala de uma casa. Então a decisão normalmente nem é sobre desempenho. É sobre onde você quer que viva a verdade sobre a sua rede. Eu quero que ela viva num arquivo que posso ler, comparar com diff e restaurar, e é por isso que minha resposta, depois de três paradas, é o Blocky.

## Referências

- Gino Eising, [Home DNS failover, taken too far on purpose](https://djieno.com/blog/home-dns-failover-obsession/) (setembro de 2026), benchmark independente de múltiplos resolvers.
- ferrous-dns, [resultados de benchmark](https://github.com/ferrous-networking/ferrous-dns/blob/main/bench/benchmark-results.md) (julho de 2026), harness dnsperf reproduzível com Pi-hole, AdGuard Home e Blocky (benchmark de fornecedor).
- SmartHomePerfected, [Pi-hole vs AdGuard Home: We Ran Both for a Week Each](https://www.smarthomeperfected.com/pi-hole-vs-adguard-home/) (julho de 2026).
- WunderTech (Frank Joseph), [AdGuard Home vs. Pi-hole in 2026](https://www.wundertech.net/adguard-home-vs-pi-hole-best-ad-blocker/) (atualizado em agosto de 2026).
- raspberry.tips, [Pi-hole vs AdGuard Home: Comparison 2026](https://raspberry.tips/en/raspberrypi-tutorials/pi-hole-vs-adguard-home-comparison) (outubro de 2026), matriz de recursos baseada na documentação.
- Documentação oficial: [Blocky](https://0xerr0r.github.io/blocky/latest/configuration/), [guia de benchmark do Pi-hole](https://docs.pi-hole.net/guides/misc/benchmark/), [wiki de comparação do AdGuard Home](https://github.com/AdguardTeam/AdGuardHome/wiki/Comparison).
