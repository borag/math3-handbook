---
title: Yüzde kaç?
source: content/S9-ratio-and-rate/06-percent/05-what-percent-is-it.md
source_hash: "9a1445c3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir takım 24 maç oynadı ve bunların 18'ini kazandı. Takım maçlarının yüzde kaçını kazandı? Burada parçayı ve bütünü biliyorsunuz, yüzdeyi bulmanız gerekiyor. Bu, üçüncü tür yüzde problemidir.

## Yüzdeyi bulmak

@fig:pct-what içindeki resim 24 maçın yüzde şeridini gösteriyor. 18 maçlık parça boyalı.

::: figure fig:pct-what {fig=s9-pct-what width=1}
18, 24'ün yüzde kaçıdır? Şerit dört eşit parçaya bölünmüştür: her parça 6 maç ve %25'tir. Boyalı parça olan 18 maç bu parçalardan 3'üdür, bu yüzden yüzdesi $\%(3 \times 25) = \%75$'tir.
:::

24 maçın 18'i, maçların $\tfrac{18}{24} = \tfrac{3}{4}$'üdür. Yüzde olarak $\tfrac{3}{4}$, %75'tir. Takım maçlarının %75'ini kazandı.

::: proposition prop:pct-what (Bir niceliği başka bir niceliğin yüzdesi olarak yazmak)
$w$ sıfırdan büyük olmak üzere, bir $w$ bütününün $a$ parçası bütünün $\%\left(\tfrac{a}{w} \times 100\right)$'üdür.
:::

::: proof
Parça, bütünün $\tfrac{a}{w}$ kesri kadardır. @prop:pct-fraction uyarınca bütünün $q$ kesri kadar olan bir parça, bütünün $\%(q \times 100)$'üdür. $q = \tfrac{a}{w}$ alın.
:::

Demek ki yüzdeyi bulmak için $\tfrac{\text{parça}}{\text{bütün}}$ kesrini yazın ve onu 100 ile çarpın.

::: example ex:pct-what-1 (Bir harcama)
Mai'nin 250 lirası var ve Mai bunun 40 lirasını bir kitaba harcıyor. Parasının yüzde kaçını harcıyor?

$\tfrac{40}{250} \times 100 = 16$. Mai parasının %16'sını harcıyor. Bütünü 100 de yapabilirsiniz: 40'ı ve 250'yi 2.5'e bölün, 16 ve 100 bulursunuz.
:::

::: example ex:pct-what-2 (Doğal sayı olmayan bir yüzde)
Bir koşucu 9 km'lik bir yarışın 7 km'sini bitiriyor. Yarışın yüzde kaçını koşmuştur?

$\tfrac{7}{9} \times 100 = \tfrac{700}{9} = 77\tfrac{7}{9}$. Onda birler basamağına yuvarlarsak yarışın %77.8'ini koşmuştur.
:::

## Birimler ve sözcüklerin sırası

Bölmeden önce parçayı ve bütünü aynı birimle yazın (bkz. @sec:order-and-units). Sorudaki sözcükler bütünü söyler: “$A$, $B$'nin yüzde kaçıdır?” sorusunda bütün $B$, parça $A$'dır.

::: example ex:pct-what-units (İki birim)
350 g, 2 kg'ın yüzde kaçıdır?

2 kg'ı 2000 g olarak yazın. O zaman $\tfrac{350}{2000} \times 100 = 17.5$. Demek ki 350 g, 2 kg'ın %17.5'idir.
:::

::: example ex:pct-what-more (Bütünden fazla)
Bir otobüste 60 koltuk var ve otobüs bir gün 84 kişi taşıyor. Kişi sayısı koltuk sayısının yüzde kaçıdır?

Bütün, koltuk sayısıdır: 60. $\tfrac{84}{60} \times 100 = 140$. Kişi sayısı, koltuk sayısının %140'ıdır.
:::

::: pitfall pit:pct-wrong-order (Bütüne bölün)
“20, 50'nin yüzde kaçıdır?” Leo $\tfrac{50}{20} \times 100 = 250$ yazıyor ve cevabı %250 buluyor. Bu yanlıştır. Bütün 50'dir, yani “-nin” ekini alan sayıdır. Bu yüzden kesir $\tfrac{20}{50}$ olur ve cevap %40'tır. Büyüklük kontrolü işe yarar: 20, 50'den küçüktür, bu yüzden cevap %100'den küçük olmalıdır.
:::

## Üç problem, tek bağıntı

Son üç kısım aynı üç nicelikle üç problem çözdü: $a$ parçası, $w$ bütünü ve $p$ yüzdesi. Bunlar tek bir bağıntıyla birbirine bağlıdır: $a = \tfrac{p}{100} \times w$. Her problemde bunlardan ikisi bilinir ve üçüncüsü sorulur.

| Bildiğiniz | İstenen | Kural | Kısım |
| --- | --- | --- | --- |
| $p$ ve $w$ | $a$ | $a = \tfrac{p}{100} \times w$ | @sec:percent-of-a-quantity |
| $a$ ve $p$ | $w$ | $w = a \times \tfrac{100}{p}$ | @sec:whole-from-a-part |
| $a$ ve $w$ | $p$ | $p = \tfrac{a}{w} \times 100$ | @sec:what-percent-is-it |

Üç kuralı ezberlemeniz gerekmez. Yüzde şeridini çizin ve bildiğiniz iki sayıyı yerlerine koyun. Şerit size üçüncüyü gösterir.

::: check chk:pct-what
1. 12, 80'in yüzde kaçıdır?
2. Bir sınıfta 32 öğrenci var ve bunların 24'ünün evcil hayvanı var. Sınıfın yüzde kaçının evcil hayvanı var?
3. 45 cm, 1.5 m'nin yüzde kaçıdır?
4. Bir gömleğin fiyatı geçen yıl 40 liraydı, şimdi 46 lira. Yeni fiyat, eski fiyatın yüzde kaçıdır?
:::
