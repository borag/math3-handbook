---
title: "Modüler temsillere ilk bakış"
source: content/A8-representations-of-finite-groups/11-modular-representations/index.md
source_hash: "3f91ac50"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Maschke teoremi, $k$'de $|G| \ne 0$ olmasını gerektirir. $k$'nin $p$ karakteristiği $|G|$'yi böldüğünde teoriden geriye ne kalır? Bu durumda $G$'nin bir **modüler temsil**i (modular representation) bir $k[G]$-modülüdür. Alt modüllerin tümleyenleri olması gerekmez ve basit modüller artık her şeyi anlatmaz. Daha $S_3$'ün $k^3$ üzerindeki etkisi bile $\mathbb{F}_2$ üzerinde ve $\mathbb{F}_3$ üzerinde farklı davranır (@fig:modr-opening).

::: figure fig:modr-opening {fig=a8-modr-opening width=0.95}
$S_3$'ün $k^3$ permütasyon modülünün alt modülleri. $\mathbb{F}_2$ üzerinde bunlar bir baklava biçimi oluşturur ve $k^3 = L \oplus V_0$'dır. $\mathbb{F}_3$ üzerinde bir zincir oluştururlar; çarpanlar $1$, $\operatorname{sgn}$ ve $1$'dir ve $(1, 1, 1)$'in gerdiği $L$ doğrusunun tümleyeni yoktur.
:::

Bu bölüm $k[G]$'yi radikaliyle, basit modülleriyle ve esas ayrışmaz modülleriyle inceler. Brauer basit modülleri $p$-düzenli sınıflarla saydı ve Brauer karakterlerini elde etmek için bu modüllerdeki özdeğerleri $\mathbb{C}$'ye yükseltti. Mod $p$ indirgeme, ardından, $D$ ayrışım matrisi yoluyla olağan karakterleri Brauer karakterlerine bağlar. Cartan matrisi $C = D^{\mathsf T}D$'dir ve bloklar ikisini de ayırır. Bir Go paketi, $\mathbb{F}_p$ üzerinde alt modülleri bir vektörü yayarak (spinning) bulur, Brauer karakterlerini hesaplar ve $S_3$, $S_4$ ve $S_5$ için $D$ ve $C$'yi bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $C_p$'nin bir modülünü karakteristik $p$'de ayrıştırmak ve Maschke teoreminin neden geçersiz olduğunu açıklamak;
- küçük bir grup cebirinin radikalini ve basit modüllerini bulmak;
- basit modülleri $p$-düzenli sınıflarla saymak;
- küçük grupların Brauer karakterlerini ve ayrışım matrislerini hesaplamak;
- Cartan matrislerini ve blokları bulmak ve eksikliği sıfır olan blokları tanımak.

## Ön koşullar

Bu kitaptan Maschke teoremi (@thm:msk-maschke, @prop:msk-converse), merkezî idempotentler (@thm:chor-central-idempotents) ve $S_3$ ile $S_4$'ün tabloları (Bölüm 4) gerekir. Bölüm 7'deki cebirsel tam sayılarla ilgili olgular da (@prop:bpq-rational, @thm:bpq-degree-divides) gerekir. A6'dan Krull-Schmidt teoremi (Bölüm 9), [[jacobson-radical|Jacobson radikali]] ve [[principal-indecomposable-module|esas ayrışmaz modüller]] (Bölüm 12) ve sonlu bölme halkaları (Bölüm 13) gerekir. A4'ten bir asal modülünde siklotomik polinomlar (Bölüm 6) ve [[jordan-block|Jordan blokları]] (Bölüm 10) gerekir.
