---
title: "Büyüme ve Gromov polinom büyüme teoremi"
source: content/G17-geometric-group-theory/03-growth/index.md
source_hash: "eedd0d4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir grubun en çok $n$ adımda ulaşabildiğiniz elemanlarını sayın. Bu sayı $\mathbb{Z}^2$ için $n^2$ gibi, bir serbest grup için $3^n$ gibi büyür. Bu sayılar grup hakkında az şey söylüyor gibi görünür. Ama Gromov 1981'de bu sayıların grubun yapısını belirleyebildiğini ispatladı. Sayı en çok $Cn^d$ ise grubun sonlu indeksli bir nilpotent alt grubu vardır. Bu teorem bu kitabın kilometre taşıdır ve Kısım 3.2-3.8 onu ispatlar.

::: figure fig:grow-opening {fig=g17-grow-opening width=1.0}
Beş grupta $n$ yarıçaplı yuvarın büyüklüğü $b(n)$, her iki eksende logaritmik ölçekle. Her nokta hesaplanmış bir değerdir. Böyle bir resimde bir $n^d$ kuvveti, eğimi $d$ olan bir doğrudur ve iki kesikli doğrunun eğimleri $2$ ve $4$'tür. Kısım 3.9, $\mathfrak{G}$ grubu hakkındadır.
:::

İspat, matematiğin birkaç alanından geçen bir yoldur. Grup üzerinde analizi, $1$'e yakın matrisleri ve tam sayı matrislerini kullanır. Her parça kendi başına bir araçtır ve bunları sonraki bölümlerde yeniden kullanırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir büyüme fonksiyonunun ilk değerlerini hesaplamak ve birçok grup için tipini bulmak;
- nilpotent grupların polinom büyümeli olduğunu ve sanal nilpotent olmayan çözülebilir grupların üstel büyümeli olduğunu ispatlamak;
- bir grup üzerinde bir harmonik fonksiyon kurmak ve harmonik fonksiyonlardan oluşan bir uzayın boyutunu sınırlamak;
- Gromov teoremini ispatlamak ve her varsayımın nerede kullanıldığını söylemek;
- büyümesi kuvvetler ile üstel fonksiyonlar arasında kalan Grigorchuk grubunda hesap yapmak.

## Ön koşullar

Bölüm 1'den kelime metriklerine (@def:wmet-word-metric), sonlu indeksli alt gruplara (@thm:wmet-finite-index) ve Heisenberg grubuna (@def:wmet-heisenberg), Bölüm 2'den de kuazi izometrilere (@prop:qiso-first) ihtiyacınız var. A3'ten çözülebilir ve nilpotent gruplara (@thm:solv-closure, @def:solv-lower-central) ve sonlu üreteçli değişmeli gruplara (@thm:fab-structure) ihtiyacınız var. Kısım 3.5, N7'deki öz-eşlenik operatörleri kullanır (@prop:sptr-kernel-range, @prop:gelf-square-root).

Bu bölümde $G$, sonlu bir $S$ üreteç kümesi olan bir gruptur ve $S$ simetriktir: $s \in S$ ise $s^{-1} \in S$ olur. $B(n)$ yuvarının $b(n)$ elemanı vardır. Cayley çizgesinin ayrıtları $x$'ten $xs$'ye gider ve $G$ soldan etki eder. Simetrik olmayan bir $T$ üreteç kümesi, $T \cup T^{-1}$ ile aynı uzunlukları verir, bu yüzden bu bir kısıtlama değildir.
