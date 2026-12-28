---
title: Yirmi soru
source: content/P5-information-theory/01-entropy-chain-rule/01-entr-opening.md
source_hash: "b102f76d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sekiz at bir yarış koşuyor. Kazanma olasılıkları şöyledir:
$$ \frac12 , \quad \frac14 , \quad \frac18 , \quad \frac1{16} , \quad \frac1{64} , \quad \frac1{64} , \quad \frac1{64} , \quad \frac1{64} . $$
Bu sayıların toplamı 1'dir. Arkadaşınız kazananı biliyor ve evet ya da hayır diye cevap veriyor. Siz kazananı az soruyla bulmak istiyorsunuz.

## İki yöntem

**Yöntem A.** Atları 1'den 8'e kadar numaralayın ve “kazananın numarası en çok 4 mü?” diye sorun. Cevap geriye dört at bırakır. İkinci soru iki at, üçüncü soru bir at bırakır. Demek ki olasılıklar ne olursa olsun üç soru her zaman yeterlidir.

**Yöntem B.** Bir cevap evet olana kadar önce at 1'i, sonra at 2'yi, at 3'ü ve at 4'ü sorun. Dört cevabın hepsi hayır ise kazanma olasılığı düşük dört attan biri kazanmıştır ve iki soru daha onu bulur. Bu, @fig:entr-questions içindeki ağaçtır.

Yöntem B, olasılığı düşük bir at için 6 soru ister; bu, yöntem A'nın istediğinin iki katıdır. Ama olasılığı düşük atlar seyrek kazanır. Tablo her kazanan için soru sayısını gösteriyor.

| Kazanan | 1 | 2 | 3 | 4 | 5 ile 8 arası, her biri |
| --- | --- | --- | --- | --- | --- |
| Olasılık | 1/2 | 1/4 | 1/8 | 1/16 | 1/64 |
| Soru sayısı | 1 | 2 | 3 | 4 | 6 |

Ortalama soru sayısı şudur:
$$ \frac12 \cdot 1 + \frac14 \cdot 2 + \frac18 \cdot 3 + \frac1{16} \cdot 4 + 4 \cdot \frac1{64} \cdot 6 = \frac12 + \frac12 + \frac38 + \frac14 + \frac38 = 2 . $$
Çok sayıda yarışta yöntem B her üç sorudan birini kazandırır.

## 2'nin özelliği nedir?

Tabloya yeniden bakın. Olasılığı $\frac12$ olan bir at bir soru, olasılığı $\frac14$ olan bir at iki soru, olasılığı $\frac1{64} = 2^{-6}$ olan bir at altı soru ister. Her durumda, olasılığı $p$ olan bir at $\log(1/p)$ soru ister; burada logaritma 2 tabanındadır. Demek ki ortalama soru sayısı şudur:
$$ \sum_{x} p(x) \log \frac1{p(x)} , $$
burada toplam atlar üzerinden alınır. Bu, Shannon'ın entropi adını verdiği formüldür. Formül her olasılık listesi için anlamlıdır, $\log(1/p(x))$ sayıları tam sayı olmadığında da.

Yöntem B'nin bir özelliği daha vardır. Her soruda iki cevap eşit olasılıklıdır. Örneğin ilk hayırdan sonra, geriye kalan $\frac12$ toplamı içinde at 2'nin olasılığı $\frac14$'tür. Demek ki her cevap hilesiz bir madenî paranın atılması gibidir ve hiçbir cevap tahmin edilemez. Bu, hiçbir sorunun boşa gitmediğini düşündürür ama hiçbir şey ispatlamaz. @ex:entr-no-fewer içinde, her yöntem ve her olasılık listesi için ortalama soru sayısının en az yukarıdaki toplam kadar olduğunu ispatlıyoruz. Olasılıkları eşit sekiz at için toplam $\log 8 = 3$ olur ve yöntem A bu değere ulaşır.

Yöntem B'nin ikinci bir okunuşu vardır ve bu okunuş bu bölümün son kısmına götürür. Cevapları hilesiz bir madenî para versin. O zaman soru ağacı bir at seçer ve her atı tam olarak yarıştaki olasılığıyla seçer. Ortalama atış sayısı 2'dir. Demek ki 2 sayısı iki şeyi ölçer: kazananı öğrenmenin maliyetini ve bir kazanan üretmenin maliyetini.

::: check chk:entr-opening
1. Olasılığı düşük dört at hiç koşmuyor ve öbür olasılıklar $\frac12$, $\frac14$, $\frac18$, $\frac18$. Bulabildiğiniz en iyi yöntemin ortalama soru sayısı kaçtır ve toplamın değeri kaçtır?
2. Yöntem A bu kısımdaki sekiz at için ortalama kaç soru ister ve neden bazılarını boşa harcar?
3. Önce “5 ile 8 arasındaki atlardan biri mi?” diye soruyorsunuz. Bu neden kötü bir ilk sorudur?
:::
