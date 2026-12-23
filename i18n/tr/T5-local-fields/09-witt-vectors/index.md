---
title: "Witt vektörleri"
source: content/T5-local-fields/09-witt-vectors/index.md
source_hash: "650eafcf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}_3$'te $14$ ile $5$'i topluyoruz. $0, 1, 2$ basamaklarıyla $14 = 2 + 1 \cdot 3 + 1 \cdot 9$ ve $5 = 2 + 1 \cdot 3$'tür. Bölüm 4'ün basamakları başkadır: Teichmüller temsilcileri. $p = 3$ için bunlar $[0] = 0$, $[1] = 1$ ve $[2] = -1$'dir ve şunu verirler:
$$ 14 = -1 - 3 - 9 + 27 , \qquad 5 = -1 - 3 + 9 . $$
@fig:lwit-opening toplamı iki sistemde de gösterir. İki sistemde de eldeler vardır, ama eldeler aynı değildir.

::: figure fig:lwit-opening {fig=t5-lwit-opening width=0.95}
$\mathbb{Z}_3$'te $14 + 5 = 19$ toplamı. Sütunlar $1, 3, 9, 27$'nin yerine geçer. Solda: ikinci ve üçüncü sütuna birer $1$ eldesiyle alışılmış basamaklar. Sağda: Teichmüller basamaklarının $a_i$ sınıfları; burada $2$ basamağı $[2] = -1$ demektir. İlk iki sütun $-2 = [1] + 3[2]$ ve $-3 = [0] + 3[2]$ verir, dolayısıyla eldeler $2$ ve $2$'dir.
:::

Alışılmış bir elde bir karşılaştırmadır: iki basamağın toplamı $p - 1$'den büyük müdür? Bu soru, üzerinde bir sıralama olmayan $\mathbb{F}_9$ gibi bir cisimde anlamsızdır. Teichmüller eldesinin daha iyi bir kuralı vardır. Eldenin $p$-inci kuvveti, basamakların tam sayı katsayılı bir polinomudur ve aynı polinom, karakteristiği $p$ olan bütün mükemmel kalan sınıfı cisimleri için işe yarar. Witt, polinomları bütün sütunlar için birden buldu.

Polinomlar, bir $A$ halkasının elemanlarının dizilerini yeni bir $W(A)$ halkasına dönüştürür. Karakteristiği $p$ olan mükemmel bir $k$ cisminden, karakteristiği $0$ ve kalan sınıfı cismi $k$ olan bir cismin tam sayılar halkasını yaparlar. Demek ki $\mathbb{Z}_p$'yi $\mathbb{F}_p$'den salt cebirle, sayıların bir limiti olmadan elde ederiz. Bu, Bölüm 4'ün eşit karakteristik için başlattığı sınıflandırmayı tamamlar. Aynı halka, mertebesi $p$ olan birim köklerin bulunmadığı $p$ karakteristiğinde, derecesi $p^n$ olan bütün devirli genişlemeleri verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- toplam ve çarpım için ilk Witt polinomlarını hesaplamak ve hepsinin katsayılarının tam sayı olduğunu ispatlamak;
- $W_n(A)$'da toplamak ve çarpmak ve hayalet bileşenleri $p$ karakteristiğinde hata yapmadan kullanmak;
- $F$, $V$ ve $[a]$ ile çalışmak ve $VF = p$ eşitliğinin ne zaman geçerli olduğunu söylemek;
- mükemmel bir $A$ halkası için $W(A)$'yı tanımak ve dönüşümleri ona yükseltmek;
- karma karakteristikli ve kalan sınıfı cismi mükemmel bir $k$ cismi olan her tam ayrık değerleme halkasını $W(k)$ ve tek bir Eisenstein polinomuyla betimlemek;
- karakteristiği $p$ olan bir cismin, derecesi $p^n$ olan devirli genişlemelerini yazmak.

## Ön koşullar

Bölüm 4'ten Teichmüller temsilcileri (@thm:lcdv-teichmuller) ve @prop:lcdv-larger-ring önermesindeki taban gerekir. Bölüm 6'dan [[unramified-extension|dallanmamış genişlemeler]] (@cor:lunr-each-degree) ve [[eisenstein-polynomial|Eisenstein polinomları]] (@thm:lunr-eisenstein) gerekir. @sec:lwit-artin-schreier kısmı A5'teki sonlu Galois teorisini kullanır. Bir alıştırma Bölüm 7'nin üst numaralamasını, @sec:lwit-view kısmı ise Bölüm 5'in $\mathbb{C}_p$ cismini kullanır.

Bu bölümde $p$ bir asal sayıdır ve bütün halkalar değişmeli ve $1$'lidir. $pA = 0$ ve $A \neq 0$ ise $A$ halkasının karakteristiği $p$'dir. O zaman $a \mapsto a^p$ bir $A \to A$ [[ring-homomorphism|halka homomorfizmasıdır]] ve ona [[frobenius-map|Frobenius dönüşümü]] denir. $F$ ve $V$ harfleri Witt vektörleri üzerindeki iki işleme ayrılmıştır, dolayısıyla burada hiçbir cismin adı $F$ değildir.
