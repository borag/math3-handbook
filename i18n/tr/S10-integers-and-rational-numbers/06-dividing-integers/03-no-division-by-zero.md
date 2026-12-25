---
title: Sıfıra bölme yok
source: content/S10-integers-and-rational-numbers/06-dividing-integers/03-no-division-by-zero.md
source_hash: "b1ccfbda"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Hesap makinesine $5 \div 0$ yazın. Hesap makinesi bir hata ya da E harfi gösterir. Çoğu insan okulda “0'a bölemezsiniz” kuralını öğrenir. Ama neden? Bölümün tanımı cevabı verir. $5 \div 0$ bölümünü bulmak için “hangi sayının 0 ile çarpımı 5 eder?” diye sorun. Bölüm 5'e göre her sayının 0 ile çarpımı 0'dır. Demek ki hiçbir sayının 0 ile çarpımı 5 etmez. @fig:idv-zero bunu gösteriyor.

::: figure fig:idv-zero {fig=s10-idv-zero width=0.8}
0 ile çarpmak her sayıyı 0'a gönderir. Hiçbir ok 5'e ulaşmaz, bu yüzden hiçbir $c$ sayısı $c \times 0 = 5$ eşitliğini sağlamaz.
:::

::: proposition prop:idv-no-zero (Sıfıra bölmede bölüm yoktur)
$a$, 0 olmayan bir sayı olsun. O zaman hiçbir $c$ sayısı $c \times 0 = a$ eşitliğini sağlamaz. Bu yüzden $a \div 0$ ifadesinin değeri yoktur. Böyle ifadelere tanımsız denir.
:::

::: proof
Bölüm 5'e göre her $c$ sayısı için $c \times 0 = 0$ eşitliği geçerlidir. $a$ 0 olmadığından $c \times 0$ hiçbir zaman $a$'ya eşit olmaz. Bu yüzden hiçbir sayı $a \div 0$ ifadesinin tanımına uymaz.
:::

Peki ya $0 \div 0$? “Hangi sayının 0 ile çarpımı 0 eder?” diye sorun. Bu kez güçlük tam tersidir. Her sayı uyar: $3 \times 0 = 0$, $(-7) \times 0 = 0$ ve $1 \times 0 = 0$. Bir bölüm tek bir sayı olmalıdır ama burada hiçbir sayı diğerlerinden daha iyi bir cevap değildir. Bu yüzden $0 \div 0$ ifadesinin de değeri yoktur.

::: proposition prop:idv-zero-over-zero (Her sayı 0 çarpı c = 0 eşitliğini sağlar)
Her $c$ sayısı için $c \times 0 = 0$'dır. Bu yüzden “hangi sayının 0 ile çarpımı 0 eder?” sorusunun tek bir cevabı yoktur ve $0 \div 0$ ifadesinin değeri yoktur.
:::

::: proof
İlk cümle, Bölüm 5'teki $c \times 0 = 0$ kuralıdır. Böylece 1 ve 2 sayılarının ikisi de soruya uyar ve bunlar farklıdır. Bir bölüm, soruya uyan tek sayıdır, bu yüzden burada bölüm yoktur.
:::

Bu yüzden hiçbir zaman 0'a bölmeyiz. $a \div b$ tanımında bu nedenle “$b$ sıfırdan farklı olmak üzere” denir. Ama 0'ı başka bir sayıya bölmekte sorun yoktur: $0 \div (-6) = 0$, çünkü $0 \times (-6) = 0$.

::: example ex:idv-zero (0 içeren bölümler)
1. $0 \div 8 = 0$ ve $0 \div (-8) = 0$.
2. $(-8) \div 0$ ifadesinin değeri yoktur.
3. $0 \div 0$ ifadesinin değeri yoktur.
4. $(-8) \div (4 + (-4))$ ifadesinin değeri yoktur, çünkü $4 + (-4) = 0$.
:::

::: example ex:idv-zero-non (Örnek olmayan bir durum)
Mia $5 \div 0 = 0$ yazıyor. Kontrol ediyor: $0 \times 0 = 0$, 5 değil. Demek ki 0 bölüm değildir. Eren $5 \div 0 = 5$ yazıyor. Kontrol ediyor: $5 \times 0 = 0$, 5 değil. Hiçbir sayı kontrolü geçemez, bu yüzden $5 \div 0$ ifadesinin değeri yoktur.
:::

## 0'a yakın sayılara bölmek

$1 \div 0$ ifadesinin değeri olarak neden çok büyük bir sayı seçmiyoruz? Bölen 0'a yaklaştığında ne olduğuna bakın. Tablo, 1'in küçük pozitif ve küçük negatif sayılara bölümünü gösteriyor.

| Bölen | $0.1$ | $0.01$ | $0.001$ | $-0.001$ | $-0.01$ | $-0.1$ |
| --- | --- | --- | --- | --- | --- | --- |
| $1 \div$ bölen | $10$ | $100$ | $1000$ | $-1000$ | $-100$ | $-10$ |

Bölen 0'a sağdan yaklaşırken bölümler sınırsızca büyür. Soldan yaklaşırken bölümler negatiftir ve mutlak değerleri sınırsızca artar. Hiçbir sayı $1 \div 0$ ifadesinin değeri olamaz. “Çok büyük bir sayı” düşüncesi bile işe yaramaz, çünkü iki tarafta işaret farklıdır.

::: example ex:idv-method-zero (Bölümün değeri var mı?)
$(-6) \div (2 - 2)$ ve $(2 - 2) \div (-6)$ ifadelerinin değeri olup olmadığına karar verin.

Adım 1. Önce parantezlerin içindeki işlemi hesaplayın: $2 - 2 = 0$.

Adım 2. Her bölümün bölenine bakın. $(-6) \div (2 - 2)$ ifadesinde bölen 0'dır. $(2 - 2) \div (-6)$ ifadesinde bölen $-6$'dır.

Adım 3. Bölen 0 olduğunda değer yoktur. Bu yüzden $(-6) \div (2 - 2)$ ifadesinin değeri yoktur.

Adım 4. Öteki bölüm $0 \div (-6) = 0$'dır. Kontrol: $0 \times (-6) = 0$.
:::

::: pitfall pit:idv-hidden-zero (Bölen gizlenmiş bir 0 olabilir)
$5 + (-5)$, $3 - 3$ ya da $(-2) \times 0$ gibi bir bölen 0'a eşittir. Bölen bir ifade olduğunda, bölme yapmadan önce değerini hesaplayın. Değer 0 ise bölümün değeri yoktur.
:::

::: check chk:idv-no-division-by-zero
1. Bunlardan hangilerinin değeri vardır: $0 \div (-3)$, $(-3) \div 0$, $0 \div 0$?
2. $(-4) \div 0$ ifadesinin neden değeri olmadığını bir çarpma işlemiyle açıklayın.
3. $1 \div (-0.001)$ ve $1 \div 0.001$ bölümlerini bulun.
4. $10 \div (7 + (-7))$ ifadesinin değeri var mı? Açıklayın.
:::
