---
title: D3'te kapsayan ağaçlar
source: content/A6-modules/04-pid-modules-at-work/08-pidm-link-d3.md
source_hash: "3b239a06"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## D3'te kapsayan ağaçlar {#sec:pidm-d3-link link=D3}

Bu kısım bölümü çizge teorisi cildine bağlar ve kitabın geri kalanı ona bağlı değildir. D3, Bölüm 10, Kirchhoff'un [[matrix-tree-theorem|matris-ağaç teoremini]] ispatlar (@thm:gmx-matrix-tree): bağlantılı bir $G$ çizgesi ve herhangi bir $v$ köşesi için, indirgenmiş Laplace matrisinin determinantı $\det L_v$, $G$'nin kapsayan ağaç sayısı $\tau(G)$'ye eşittir. Kapsayan ağaçlar, $G$'nin içinde yer alan ve bütün köşelerini içeren ağaçlardır. @thm:pidm-critical-order ile birlikte bu şunu verir:
$$ |K(G)| = \det L_q = \tau(G) . $$
Demek ki kritik grup, mertebesi kapsayan ağaç sayısına eşit olan bir gruptur ve @thm:pidm-recurrent-group gereğince kum yığınının kalıcı konfigürasyonları, kapsayan ağaçlar kadardır.

@sec:pidm-critical içindeki örnekler D3'teki sayımlarla uyuşur. $C_n$ döngü çizgesinin $n$ kapsayan ağacı vardır, her biri dışarıda bırakılan bir ayrıta karşılık gelir ve $K(C_n) \cong \mathbb{Z}/n$ olur (@prop:pidm-cycle). $K_n$ tam çizgesinin Cayley formülü gereğince $n^{n-2}$ kapsayan ağacı vardır (@cor:gmx-cayley-third) ve $K(K_n) \cong (\mathbb{Z}/n)^{n-2}$ olur (@prop:pidm-complete). Köşegenli kare, bir ayrıtı çıkarılmış $K_4$'tür. @fig:gmx-cauchy-binet içindeki resim onun $8$ kapsayan ağacını, köşeler için başka adlarla gösterir. Kritik grubu $\mathbb{Z}/8$'dir. @exr:pidm-compute içindeki tekerleklerin $16, 45, 121, 320, \dots$ kapsayan ağacı vardır.

İki cilt aynı determinanta iki taraftan bakar. D3, $\det L_v$ determinantını Cauchy-Binet formülüyle (@thm:gmx-cauchy-binet) açar ve her kapsayan ağaç için bir $1$ terimi olan bir toplam elde eder. Bu bölüm ise $L_q$'yu Smith normal biçimine indirger ve değişmez çarpanlar $\tau(G)$ sayısını devirli grupların mertebelerine ayırır. $\tau(G)$ sayısı grubu belirlemez: $C_{16}$ döngü çizgesinin ve $K_4$ tam çizgesinin ikisinin de $16$ kapsayan ağacı vardır, ama kritik grupları $\mathbb{Z}/16$ ve $\mathbb{Z}/4 \oplus \mathbb{Z}/4$'tür.
