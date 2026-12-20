---
title: PFR projesi
source: content/F4-formal-mathematics/10-large-projects/04-blue-pfr.md
source_hash: "15674fdc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Liquid Tensor Experiment bir buçuk yıl sürdü. Üç yıl sonra, ünlü bir sanının yeni bir ispatı, makale bir dergiye gitmeden önce üç haftada kontrol edildi.

## Sanı

$A$, $\mathbb{F}_2^n$ içinde sonlu bir vektör kümesi olsun. Burada $\mathbb{F}_2^n$, iki elemanlı cisim üzerindeki $n$ uzunluğundaki vektörlerin kümesidir. $A + A$ toplam kümesi, $a, b \in A$ olmak üzere bütün $a + b$ toplamlarının kümesidir. $A$ bir alt uzaysa $A + A = A$ olur. Freiman ve Ruzsa karşıtını sordu: $A + A$ küçükse $A$ bir alt uzaya yakın mıdır? Katalin Marton güçlü bir biçimini ileri sürdü. Bu biçim bugün polinom Freiman-Ruzsa sanısı ya da PFR diye anılır. $\lvert A + A \rvert \le K \lvert A \rvert$ ise $A$, en çok $\lvert A \rvert$ elemanlı bir alt uzayın en çok $2K^{12}$ ötelemesiyle örtülür. 12 üssü önemli değildir: önemli olan, sınırın $K$'nin bir kuvveti olmasıdır.

9 Kasım 2023'te Tim Gowers, Ben Green, Freddie Manners ve Terence Tao bir ispat yayımladı [@gowers2025]. İspat kısaydı, 33 sayfaydı ve kümelerin büyüklükleri yerine rastgele değişkenlerin entropisini kullanıyordu.

## Üç hafta

12 Kasım'da Tao, ispatın bir blueprint'iyle bir Lean projesi başlattı [@pfr2023]. Yaël Dillies projeyi kurmasına yardım etti. Tao blueprint'i makalenin biçiminde yazdı, ama her adımı bir etiketi ve `\uses` olan bir lemma olarak koydu. Projeyi 18 Kasım'da blogunda anlattı [@tao2023]. 20'den fazla kişi düğümleri üstlendi ve Lean'in Zulip sohbetinde konuştu. 5 Aralık'ta bağımlılık çizgesi yeşile döndü: her düğüm ispatlanmıştı ve ana teoremin `sorry` içermeyen bir ispatı vardı.

@fig:blue-pfr-nodes içindeki resim çalışmayı gün gün gösterir. İki şey öne çıkar. Birincisi, blueprint iş başlamadan önce bitmemişti: makalenin adımları daha çok lemmaya bölündükçe ilk iki haftada 41 düğüm arttı. İkincisi, iş başta hızlı, sonda yavaştı. Sonuçtaki 94 düğümün yarısı dokuz gün sonunda ispatlanmıştı, ama son beş düğüm bir hafta sürdü.

::: figure fig:blue-pfr-nodes {fig=f4-blue-pfr-nodes width=1.0}
PFR blueprint'indeki düğümler, 15 Kasım ile 5 Aralık 2023 arasında gün gün: bütün düğümler (kesikli çizgi) ve ispatlanan düğümler (düz çizgi). Blueprint, çalışma sürerken 53 düğümden 94 düğüme büyüdü. Veriler, deponun geçmişindeki `\leanok` işaretlerinden, her günün sonunda UTC'ye göre alınmıştır.
:::

## İş nasıl bölündü

PFR ispatı, Mathlib'in sahip olmadığı bir teori gerektiriyordu: sonlu sayıda değer alan rastgele değişkenlerin entropisi. Blueprint bu teoriyle başladı. İlk düğümleri entropiyi, koşullu entropiyi ve karşılıklı bilgiyi tanımladı ve bunların temel yasalarını ispatladı. İkinci katman iki rastgele değişken arasındaki Ruzsa uzaklığını tanımladı ve yasalarını ispatladı. Makalenin ispatı en üstte yer aldı. Her katman, altındaki katmanın önermeleri Lean'de yazılır yazılmaz başlayabilirdi, çünkü ispatlar `sorry` arkasında bekleyebilirdi.

Kısım 10.2'deki program, 94 düğümlü ve 191 yaylı son çizgeyi okuyabilir. En uzun yolu 17 düğümdür. Her çalışan günde bir düğüm yaparsa 8 çalışan 17 gün, 4 çalışan 24 gün, 2 çalışan 47 gün ister. Gerçek projede daha çok kişi vardı, ama düğümlerinin büyüklükleri çok farklıydı ve çizge onlar çalışırken değişti.

Biçimsel ispat bir hata da buldu. Makalenin ilk sürümündeki bir önermede işaret yanlıştı ve makalenin ikinci sürümü bunun için biçimselleştirmeye teşekkür eder. Hata küçüktü ve ispat doğruydu. Ama bu, bir hakemin gözünden kaçabilecek, bir ispat denetleyicisinin ise kaçırmayacağı türden bir sürçmedir.

::: check chk:blue-pfr
1. $A$ bir alt uzay olduğunda PFR'nin içeriği nedir?
2. Ruzsa uzaklığı üzerindeki çalışma, entropinin bütün yasaları ispatlanmadan neden başlayabildi?
3. Çalışan sayısı ne olursa olsun, 17 gün projenin planı için neden bir alt sınırdır?
:::
