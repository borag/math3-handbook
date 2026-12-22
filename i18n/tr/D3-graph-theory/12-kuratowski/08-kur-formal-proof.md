---
title: Dört renk teoreminin biçimsel bir ispatı
source: content/D3-graph-theory/12-kuratowski/08-kur-formal-proof.md
source_hash: "f55e3d0a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 6'daki ispatlar bir soru bırakıyor: programların doğru olduğunu nereden biliriz? 2005'te G. Gonthier, B. Werner ile birlikte bu soruyu, bir ispat asistanının baştan sona kontrol ettiği bir ispatla yanıtladı [@gonthier2008]. Bu kısım, o ispatın bu bölümle bağlantılı kısımlarını anlatır.

::: theorem thm:kur-gonthier (Coq ile kontrol edilmiş dört renk teoremi) {lean="none: a statement about a proof in Coq, so it has no mathematical content to state in Lean"}
Düzlemdeki sonlu sayıda bölgeli haritalar için dört renk teoreminin Coq ispat asistanının mantığında bir ispatı vardır ve Coq bu ispatı kontrol eder.
:::

İspat, N. Robertson, D. Sanders, P. Seymour ve R. Thomas'ın planını izler (@thm:kur-rsst).

## Topolojisiz haritalar

Bir ispat asistanı tanımlara ihtiyaç duyar ve düzlemin topolojisini biçimselleştirmek zordur. Bu yüzden ispat, Kısım 7'deki döndürme sistemlerine yakın, kombinatoryal bir nesneyle çalışır: bir [hiperharita]{.idx} ile. Bir hiperharita, dartlardan oluşan sonlu bir $D$ kümesi ile, $\alpha \circ \nu \circ \varphi$ çarpımı birim permütasyon olacak biçimde üç $\alpha$, $\nu$ ve $\varphi$ permütasyonundan oluşur. Bir döndürme sisteminde $\alpha$ bir dartı ters çevirir, $\nu$ bir dartı ilk köşesindeki devirli sırada geriye doğru döndürür, $\varphi$ ise bir yüz yürüyüşünde sonraki darta geçiş adımıdır.

$\alpha$, $\nu$ ve $\varphi$ permütasyonlarının devirleri ayrıtları, köşeleri ve yüzleri verir. Şu eşitliği sağlayan bir hiperharitaya düzlemsel denir:
$$ E + N + F = |D| + 2C , $$
burada $E$, $N$, $F$ ve $C$ sırasıyla $\alpha$, $\nu$, $\varphi$ permütasyonlarının devirlerini ve bileşenleri sayar. Bağlantılı bir çizgenin döndürme sisteminde $|D| = 2m$, $E = m$ ve $C = 1$ olur ve denklem $n - m + f = 2$ biçimini alır. Bu, @def:kur-genus içindeki cins 0 demektir. Böylece biçimsel ispat, Euler formülünü düzlemselliğin tanımı olarak kullanır ve @thm:kur-genus-integer içindeki eşitsizlik, permütasyonlar hakkında bir teorem olur. Gonthier, bu tanımın Jordan eğri teoreminin kombinatoryal bir biçimiyle uyuştuğunu gösterir ve sonunda gerçek düzlemdeki haritalar için önermeyi türetir.

## İspatın içinde hesaplama

633 konfigürasyonun indirgenebilirliği uzun hesaplamalar gerektirir. Biçimsel ispatta her kontrol, Coq dilinde yazılmış bir programdır ve programın doğru olduğunu gösteren bir ispat eşlik eder. Coq programı kendi denetleyicisinin içinde çalıştırır ve “doğru” sonucu bir ispat adımı olur. Bu yönteme [yansıtma ile ispat]{.idx} denir.

Güven, 1976 ve 1997 programlarından Coq'un denetleyicisine kayar. Denetleyici küçük bir programdır ve Coq'taki her ispat için aynıdır. Dört renk teoremine güvenmek için artık bu denetleyiciye, onu çalıştıran bilgisayara ve önermeye güvenilir: haritaların, boyamaların ve düzlemin tanımları ne demek istediğimizi söylemelidir. İspatın kendisi için güven gerekmez.

## Lean'de

D1'de belirtildiği gibi Mathlib'de henüz düzlemsel çizge yoktur ve dört renk teoreminin bir ispatı da yoktur. Biçimsel bir sürüm bu bölümün tanımlarına ihtiyaç duyar: düzlem haritaları, yüzler ya da cinsleriyle birlikte döndürme sistemleri. Mathlib'de boyamalarla ve sonlu çizgelerle ilgili kısımlar vardır. F1 Bölüm 12, Lean'de ispatların nasıl okunup yazılacağını gösterir ve F4 böyle bir kütüphanenin nasıl büyüdüğünü gösterir.

::: check chk:kur-formal-proof
1. $m$ ayrıtlı bağlantılı bir çizgenin döndürme sistemi için hiperharitanın kaç dartı vardır ve $\alpha$'nın her devrinin uzunluğu kaçtır?
2. Dört renk teoreminin biçimsel ispatına güvenen biri neye güvenmelidir?
:::
