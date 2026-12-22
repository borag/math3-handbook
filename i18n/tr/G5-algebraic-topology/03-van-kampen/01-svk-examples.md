---
title: "Uzayları yapıştırmak, grupları yapıştırmak"
source: content/G5-algebraic-topology/03-van-kampen/01-svk-examples.md
source_hash: "5ed9f2eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X = S^1 \vee S^1$ sekiz şekli olsun; taban noktası, iki çemberin ortak noktası $x_0$ olsun. @fig:svk-opening içindeki gibi $a$, $x_0$'da sol çemberin çevresinde bir kez dolanan ilmek, $b$ ise sağ çemberin çevresinde bir kez dolanan ilmek olsun. Bu kısmın sorusunu ifade etmek kolaydır. $[a]$ ve $[b]$ sınıfları $\pi_1(X, x_0)$'da değişmeli midir? Yani $a \cdot b$ ilmeği, uçlar sabitken $b \cdot a$ ilmeğine homotop mudur?

## Bölüm 2 ne verir

Bölüm 2 yanıtın bir parçasını verir. Çemberin temel grubu $\mathbb{Z}$'dir ve bir kez dolanan ilmek tarafından üretilir (@thm:fgrp-circle). $r_a \colon X \to S^1$, sol çember üzerinde birim dönüşüm olan ve sağ çemberi $x_0$ noktasına gönderen dönüşüm olsun. İki çember $X$'te kapalı olduğundan ve iki dönüşüm $x_0$'da aynı değeri aldığından, $r_a$ yapıştırma lemması (@thm:tmap-pasting) gereğince süreklidir. İndüklenmiş homomorfizma (@def:fgrp-induced) $[a]$'yı $\mathbb{Z}$'nin $1$ üretecine, $[b]$'yi $0$'a gönderir. Sol çemberi çökerten $r_b$ dönüşümü bunun tersini yapar. Demek ki $(r_a, r_b)$ çifti şu homomorfizmayı verir:
$$ \pi_1(X, x_0) \to \mathbb{Z}^2, \quad [a] \mapsto (1, 0), \quad [b] \mapsto (0, 1). $$
Bu homomorfizma örtendir. Demek ki $[a] \neq 1$, $[b] \neq 1$ ve $[a] \neq [b]$ olur, dahası $(m, n) \in \mathbb{Z}^2$ için $[a]^m [b]^n$ sınıflarının hepsi farklıdır.

Ama bu homomorfizma soruyu yanıtlayamaz. Hedefi değişmelidir, bu yüzden $[a][b]$ ile $[b][a]$'yı aynı $(1, 1)$ elemanına gönderir. Değişmeli bir gruba giden her homomorfizma aynısını yapar. $[a][b]$'yi $[b][a]$'dan ayırmak için $\pi_1(X, x_0)$'dan değişmeli olmayan bir gruba giden bir homomorfizmaya ihtiyacımız var ve Bölüm 2 böyle bir homomorfizma vermez. Bölüm 2'nin hesapladığı gruplar yalnızca $\mathbb{Z}$, $\mathbb{Z}^n$ çarpımları ve aşikâr gruptur ve bunların hepsi değişmelidir.

Simit, sorunun boş olmadığını gösterir. Simidin karesinin sınırı, $T^2$'de $X$'in bir kopyası olur; $a$ ve $b$ kenarların görüntüleridir. $T^2$'de iki ilmek değişmelidir: $\pi_1(T^2) \cong \mathbb{Z}^2$ olur (@prop:fgrp-product) ve @fig:svk-opening içindeki resmin (c) panelinde olduğu gibi, karenin kendisi $a \cdot b$'den $b \cdot a$'ya bir homotopi verir. Demek ki yanıt, ilmeklerin çevresindeki uzaya bağlıdır. $X$'te üzerinden kaydırılacak bir kare yoktur ve $a \cdot b$ ile $b \cdot a$'nın $X$'te homotop olmadığını göreceğiz. İspat, bir uzayın grubunu parçalarının gruplarından hesaplamanın bir yolunu gerektirir.

## Kelimeler ve bağıntılar

Yanıt, üreteçler ve bağıntılarla verilen bir gruptur, bu yüzden A3'ün dilini hatırlatırız. $S$ bir küme olsun. $S$'de bir kelime, $s \in S$ için $s$ ve $s^{-1}$ harflerinin sonlu bir dizisidir ve hiçbir harf tersinin yanında durmuyorsa indirgenmiştir. $F(S)$ [[free-group|serbest grubu]], “birleştir ve indirge” çarpımıyla indirgenmiş kelimelerin kümesidir (@def:pres-free-group). Her kelimenin tek bir indirgenmiş biçimi vardır (@thm:pres-reduced-unique). $S$'den bir $G$ grubuna giden her $f$ dönüşümü, tek bir $F(S) \to G$ homomorfizmasına genişler (@thm:pres-universal).

$R \subseteq F(S)$ olsun. [[group-presentation|Sunumu]] $\langle S \mid R \rangle$ olan grup $F(S) / \langle\langle R \rangle\rangle$'dir, yani $R$'nin normal kapanışına, $R$'yi içeren en küçük normal alt gruba göre bölümdür (@def:pres-presentation). $\langle S \mid R \rangle$'den çıkan bir homomorfizma, $S$ üzerinde, $F(S)$'ye genişlemesi $R$'nin her elemanını birim elemana gönderen bir dönüşümdür. Bu, von Dyck teoremidir (@thm:pres-dyck). Her grup bir serbest grubun bölümü olduğundan, her grubun bir sunumu vardır (@prop:pres-every-group).

Bu bölümde üç sunum tekrar tekrar ortaya çıkar:
$$ \langle a \mid \varnothing \rangle \cong \mathbb{Z}, \qquad \langle a \mid a^n \rangle \cong \mathbb{Z}/n, \qquad \langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2 . $$
Sonuncusu @prop:pres-z2 önermesidir. İki harf üzerindeki serbest grup $F_2 = \langle a, b \mid \varnothing \rangle$'dir ve bu grupta $a b$ ve $b a$ indirgenmiş kelimeleri farklıdır, dolayısıyla $F_2$ değişmeli değildir.

## Yanıt ve plan

Kısım 3.3, $\pi_1(X, x_0)$'ın $[a]$ ve $[b]$ üzerindeki serbest grup olduğunu ispatlar (@ex:svk-figure-eight). Demek ki $[a][b] \neq [b][a]$ olur ve sekiz şeklinin homotopi tipi ne simidinkidir ne de çemberinki. Araç, Seifert ile van Kampen'in teoremidir. Bir uzay, açık $U$ ve $V$ kümelerinin birleşimi olsun; $U$, $V$ ve $U \cap V$ yol bağlantılı olsun. Teorem, $U \cup V$'nin grubunun, yalnızca $U \cap V$'nin grubundan çıkan homomorfizmalara bağlı bir kuralla $U$ ve $V$'nin gruplarından kurulduğunu söyler.

Kısım 3.2, kuralın ihtiyaç duyduğu grupları kurar: serbest çarpım ve birleştirilmiş serbest çarpım. Kısım 3.3 teoremi ispatlar. Kısım 3.4 ile 3.6 arası onu çizgelere, hücre yapıştırılmış uzaylara, yüzeylere ve uzaydaki iki düğüme uygular. Kısım 3.7 kuralı F6'nın diliyle bir ileri itme olarak açıklar.

Simit, hücre kompleksleri için yanıtı şimdiden sezdirir. Simit, $a b a^{-1} b^{-1}$ ilmeği boyunca bir disk yapıştırılmış sekiz şeklidir. Grubu $\langle a, b \mid a b a^{-1} b^{-1} \rangle$, sekiz şeklinin grubuna bir bağıntının, yani diskin kelimesinin eklenmiş hâlidir. Kısım 3.5 bunun her disk için olduğunu ispatlar.

::: check chk:svk-examples
1. $r_a \colon X \to S^1$ yukarıdaki dönüşüm olsun. $a \cdot b \cdot a^{-1} \cdot a \cdot a$ ilmeğinin sınıfının $(r_a)_*$ altındaki görüntüsünü bulun.
2. $F_2 = F(\{ a, b \})$'de $a b b^{-1} a^{-1} b$'nin ve $a^{-1} b a b^{-1} b a^{-1}$'in indirgenmiş biçimlerini bulun.
3. Bir $G$ grubundan değişmeli bir gruba giden her homomorfizma, neden bütün $g, h \in G$ için $g h g^{-1} h^{-1}$'i birim elemana gönderir?
:::
