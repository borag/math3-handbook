---
title: "Kompakt olmayan yarı basit gruplar: Cartan ve Iwasawa ayrışımları"
source: content/G12-lie-groups/11-noncompact-groups/index.md
source_hash: "8a053fd8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ matrisi birim çemberi bir elipse götürür. Bunu, elipsin eksenleri boyunca tek bir uzatma yapar. Kayma, koordinat eksenleri boyunca uzatma ve dönme de uygulayabiliriz (@fig:ncss-opening). Hangi matris gruplarında böyle çarpanlara ayrılışlar vardır ve çarpanlar grup hakkında ne söyler?

::: figure fig:ncss-opening {fig=g12-ncss-opening width=1.0}
Birim çemberin $g = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ altındaki görüntüsü, üç yoldan. Üstte: elipsin eksenleri boyunca tek bir uzatma. Ortada: döndürme, koordinat eksenleri boyunca uzatma, geri döndürme. Altta: kayma, uzatma, dönme. Noktalar, çemberin iki noktasının nereye gittiğini gösterir.
:::

Kompakt bağlantılı bir grubun bir maksimal simidi vardır ve grubun bütün elemanları bu simidin elemanlarına eşleniktir. $SL(n, \mathbb{R})$ gibi bir grupta bu geçerli değildir. Yeni fikir, grubu bir $K$ alt grubuyla karşılaştırmaktır; merkez sonluysa $K$, en büyük kompakt alt gruplardan biridir. $G$'nin, $K$ ile bir Öklid uzayının çarpımı olduğunu ispatlıyoruz. Uzatmalardan oluşan değişmeli bir $A$ grubu ve onun $K$ altındaki görüntüleri bu uzayı tarar. Bölüm 8'in kökleri, bu uzatmaların özdeğerleri olarak geri döner.

Kısım 11.1 bir matrisi çarpanlara ayırır. Kısım 11.2 ve 11.3 $K$'yi kurar, Kısım 11.4 kısıtlanmış kökleri içerir. Kısım 11.5 Iwasawa ayrışımını ispatlar, Kısım 11.6 Haar ölçüsünü çarpanlar cinsinden hesaplar. Kısım 11.7 $SL(n)$'yi hücrelere ayırır. Kısım 11.8 klasik grupları listeler, Kısım 11.9'da algoritmalar vardır. Kısım 11.10 simetrik uzaylara bir bakıştır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- gerçek bir yarı basit Lie cebirinin bir Cartan involüsyonunu ve onun iki özuzayını bulmak;
- bağlantılı bir yarı basit grubun $K$ grubunun kompakt olup olmadığına karar vermek ve kompakt bir alt grubu eşlemeyle $K$'nin içine taşımak;
- klasik bir grubun kısıtlanmış köklerini katlılıklarıyla hesaplamak;
- bir matrisi $kan$ ve $k_1ak_2$ biçiminde çarpanlara ayırmak ve hangi çarpanların biricik olduğunu söylemek;
- bu koordinatlarda yarı basit bir grup üzerinde integral almak;
- bir matrisin $BwB$ hücresini ve bir bayrak manifoldunun hücrelerinin boyutlarını bulmak.

## Ön koşullar

Bölüm 3'ten: kapalı alt gruplar, kutupsal ayrışım ve bölüm uzayları. Bölüm 4'ten: örtü grupları. Bölüm 5'ten: Haar ölçüsü ve kompakt gruplar üzerinde ortalamalar. Bölüm 8'den: maksimal simitler. Bölüm 10'dan: her karmaşık yarı basit Lie cebirinin kompakt bir gerçek formu vardır. A9'dan: Killing formu ve kök sistemleri. A2'den: spektral teorem. Bölüm 12, $SL(n, \mathbb{R})$'yi Gram-Schmidt yöntemiyle çarpanlara ayırır; bu bölüm bunu yalnızca karşılaştırma için anar.
