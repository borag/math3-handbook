---
title: "Cebirsel tam sayılar ve Burnside'ın $p^a q^b$ teoremi"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/index.md
source_hash: "b0bc3267"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A_5$ grubu basittir ve değişmeli değildir; mertebesi $60 = 2^2 \cdot 3 \cdot 5$'tir. $1000$'in altında, değişmeli olmayan öteki basit grupların mertebeleri $168 = 2^3 \cdot 3 \cdot 7$, $360$, $504$ ve $660$'tır. Bu mertebelerin her birinin en az üç farklı asal çarpanı vardır (@fig:bpq-opening). Bu bir rastlantı mıdır? Burnside 1904'te rastlantı olmadığını ispatladı: mertebesinin en çok iki asal çarpanı bulunan bir grup çözülebilirdir. İspatı karakterleri ve yeni bir fikri birlikte kullanır. Karakterlerin değerleri cebirsel tam sayılardır ve rasyonel olan bir cebirsel tam sayı bir tam sayıdır.

::: figure fig:bpq-opening {fig=a8-bpq-opening width=0.95}
$1$'den $200$'e kadar olan sayılar, her birinde $25$ sayı bulunan sekiz satırda. Bir hücrenin rengi, farklı asal çarpanların sayısını verir: bir, iki, üç ya da daha fazla. $1$'in hücresi boştur. $A_5$ ve $\mathrm{GL}_3(\mathbb{F}_2)$ basit gruplarının $60$ ve $168$ mertebeleri işaretlenmiştir. İkisi de, üç ya da daha fazla asal çarpanı olan $31$ sayının arasındadır.
:::

Bu bölüm cebirsel tam sayıları, yani tam sayı katsayılı monik polinomların köklerini tanımlar. Bunlar bir halka oluşturur ve bu halkanın $\mathbb{Q}$ ile kesişimi $\mathbb{Z}$'dir. Karakter değerleri cebirsel tam sayılardır; Bölüm 3'teki merkezî karakterlerin değerleri de öyledir. Bundan iki sonuç çıkar. İndirgenemez bir karakterin derecesi grubun mertebesini böler; Burnside'ın bir lemması da, büyüklüğü derece ile aralarında asal olan bir sınıf üzerindeki değerleri denetler. Bu lemma, A3'ün ispatsız ifade ettiği Burnside'ın $p^a q^b$ teoremini verir. İkinci bir teorem, Frobenius'un teoremi, az sayıda sabit noktayla etki eden bir grupta bir normal alt grup bulur. Bir Go paketi, bir tablonun merkezî karakterlerini hesaplar ve bunların cebirsel tam sayılar olduğunu kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sayının cebirsel tam sayı olup olmadığına, monik bir polinomla ya da sonlu üreteçli bir modülle karar vermek;
- indirgenemez bir karakterin derecesinin grubun mertebesini böldüğünü ispatlamak;
- bir tablonun merkezî karakterlerini hesaplamak ve değerin $0$ olmak ya da en büyük mutlak değeri almak zorunda olduğu hücreleri bulmak;
- Burnside'ın $p^a q^b$ teoremini sınıf lemmasından ispatlamak;
- bir Frobenius grubunu tanımak ve Frobenius çekirdeğini karakterlerle bulmak.

## Ön koşullar

Bölüm 3'ten ortogonallik bağıntıları (@thm:chor-orthogonality), sınıf toplamları ve merkezî karakterler (@prop:chor-class-sums, @def:chor-central-character) ve sanal karakterler (@prop:chor-virtual-irreducible) gerekir. Bölüm 4'ten sütun ortogonalliği (@thm:ctab-column-orthogonality), çekirdekler (@prop:ctab-kernel) ve $A_5$'in tablosu (@thm:ctab-a5) gerekir. Bölüm 5'ten indüklenmiş karakterler (@thm:indr-induced-character) gerekir. A3'ten [[p-group|p-grupları]] ve [[conjugacy-class|eşlenik sınıfları]] (Bölüm 4), [[sylow-subgroup|Sylow alt grupları]] (Bölüm 5) ve [[solvable-group|çözülebilir gruplar]] (Bölüm 10) gerekir. A4'ten Gauss lemması (Bölüm 5) ve $\mathbb{Z}^n$'nin alt modülleri (Bölüm 9) gerekir.
