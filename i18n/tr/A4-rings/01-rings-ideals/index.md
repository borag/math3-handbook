---
title: Halkalar, idealler ve homomorfizmalar
source: content/A4-rings/01-rings-ideals/index.md
source_hash: "ddd965b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On iki saatli saatin, yani $\mathbb{Z}/12$'nin çarpım tablosunu @fig:rng-opening içindeki gibi yazın. Bazı satırlarda $1$ var: $1$, $5$, $7$ ve $11$ sayılarının tersi vardır. Başka satırlarda ilk sütunun dışında bir $0$ var: $3 \cdot 4 = 0$ ve $2 \cdot 6 = 0$, oysa hiçbir çarpan $0$ değil. Sıfırdan farklı her satır bu iki türden birindedir, hiçbiri ikisinde birden değildir. Tam sayılarda böyle çarpımlar yoktur, rasyonel sayılarda ise sıfırdan farklı her sayının tersi vardır. Saat, bu ikisinin arasında durur.

::: figure fig:rng-opening {fig=a4-rng-opening width=0.75}
$\mathbb{Z}/12$'nin çarpım tablosu. $1, 5, 7, 11$ tersinir elemanlarının başlıkları bir tonda, $2, 3, 4, 6, 8, 9, 10$ sıfır bölenlerinin başlıkları başka bir tondadır. $0$ içeren hücre koyudur, $1$ içeren hücre daire içine alınmıştır. Daire içine alınmış her hücre bir tersinir elemanın satırındadır ve daire içine alınmış hücresi olmayan sıfırdan farklı her satırın, $0$ sütunu dışında koyu bir hücresi vardır.
:::

Halka, toplama ve çarpma işlemleri olan ve bu işlemlerin, belki $ab = ba$ ile terslerin varlığı dışında, olağan aritmetik kurallarına uyduğu bir kümedir. Tam sayılar, $n$ modülünde tam sayılar, polinomlar, kare matrisler ve gerçek fonksiyonlar birer halkadır. A3 her seferinde tek bir işlemi inceledi. Bu cilt, dağılma özelliğiyle birbirine bağlı iki işlemi inceler. Bu bağ yeni olaylar doğurur: sıfır bölenler, tersinir elemanlar ve gruplardaki normal alt grupların rolünü oynayan idealler.

Bölüm aksiyomları verir ve örnekleri toplar. Sonra bir halkanın özel elemanlarını, alt halkaları, iki işlemi de koruyan dönüşümleri ve idealleri inceler. İdeallerin ilk kullanımıyla biter: bir değişmeli halka, ancak ve ancak iki bariz ideal dışında ideali yoksa bir cisimdir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki işlemli bir kümenin halka olup olmadığını test etmek ve $0a = 0$ ile $(-a)b = -(ab)$ gibi kuralları aksiyomlardan çıkarmak;
- $\mathbb{Z}/n$'de, matris halkalarında, polinom halkalarında, $\mathbb{Z}[i]$'de ve kuaterniyonlarda hesap yapmak;
- $\mathbb{Z}/n$ gibi bir halkanın tersinir elemanlarını, sıfır bölenlerini, nilpotent elemanlarını ve idempotent elemanlarını bulmak;
- bir alt kümenin alt halka ya da ideal olup olmadığını ve bir dönüşümün halka homomorfizması olup olmadığını test etmek;
- bir halka homomorfizmasının çekirdeğini ve görüntüsünü bulmak;
- $\mathbb{Z}$ ve $\mathbb{Z}/n$ halkalarının ideallerini bulmak, iki idealin toplamını, çarpımını ve kesişimini oluşturmak;
- bir halkanın cisim olup olmadığına ideallerinden karar vermek.

## Ön koşullar

İspatlar üzerine eşlik eden ciltten [[equivalence-relation|denklik bağıntıları]] (Bölüm 6), [[divides|bölünebilme]], [[greatest-common-divisor|en büyük ortak bölen]] ve [[extended-euclidean-algorithm|genişletilmiş Öklid algoritması]] (Bölüm 8) ile [[residue-class|kalan sınıfları]] ve [[congruence|denklikler]] (Bölüm 9) gerekir. A1'den [[matrix-product|matris çarpımı]] (Bölüm 3), [[field|cisimler]] (Bölüm 4) ve [[determinant|determinant]] (Bölüm 7) gerekir. A3'ten [[group|gruplar]] ve [[abelian-group|değişmeli gruplar]] (Bölüm 1), [[subgroup|alt gruplar]] (Bölüm 2), [[group-homomorphism|homomorfizmalar]] ve [[group-kernel|çekirdekleri]] (Bölüm 3) ile bir alıştırma için [[class-equation|sınıf denklemi]] (Bölüm 4) gerekir.
