---
title: Kalın eğriler
source: content/G9-differential-topology/05-tubular-neighbourhoods/01-tubn-opening.md
source_hash: "a641bcbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:tubn-opening iki şerit gösteriyor. Birincisinin iki kenarı, ikincisinin bir tane kenarı vardır. Bu kısım, kapalı bir eğrinin çevresindeki ince bir şeridin üçüncü bir biçimi olmadığını gösterir.

## İki şerit, daha fazlası değil

$C$, sınırı olmayan bir $M$ yüzeyinde kapalı bir eğri, yani $1$ boyutlu, sınırı olmayan, kompakt ve bağlantılı bir altmanifold olsun. @lem:trnv-compact-tube gereğince, küçük bir $c > 0$ için $C$'nin bir komşuluğu, kısa normal vektörlerin $D_c\nu_C$ kümesi gibi görünür. [[normal-bundle|Normal demet]] $\nu_C$, bir çember üzerinde bir doğru demetidir. @thm:vbd-line-bundles-circle gereğince izomorfizma farkıyla böyle iki demet vardır: silindir ve Möbius şeridi. Bir normal vektörün $|v|$ uzunluğu, $v$ yerine $-v$ geldiğinde değişmez. Bu yüzden $|v| \leq c/2$ koşulunu sağlayan vektörler, ortasında $C$ bulunan bir kapalı dairesel halka ya da bir kapalı Möbius şeridi oluşturur.

Demek ki şerit için bir bitlik bilgi gerekir ve bu bilgi normal demettedir. Önceki bölümlerden üç olgu, bu bitin nasıl bulunacağını söyler.

- Yönlendirilebilir bir yüzeyde her kapalı eğri iki yanlıdır ve şeridi bir dairesel halkadır (@prop:mint-one-sided).
- $C$'nin şeridi ancak ve ancak modulo $2$ olarak $C \cdot C = 1$ ise bir Möbius şerididir (@prop:mint-one-sided).
- $C$, $C$ yakınında tanımlı ve türevi $C$ boyunca $0$ olmayan bir fonksiyonun seviye kümesiyse, gradyan sıfırı olmayan bir normal alandır. Bu yüzden şerit bir dairesel halkadır.

::: example ex:tubn-klein-curves (Klein şişesi üzerinde dört eğri)
$K$, $\mathbb{R}^2$'nin $(x, y) \mapsto (x, y + 1)$ ve $(x, y) \mapsto (x + 1, -y)$ dönüşümlerine göre bölümü olsun. $\partial/\partial y$ normal vektörünü $y = 0$ doğrusunun görüntüsü boyunca, $x = 0$'dan $x = 1$'e kadar izleyin. İkinci dönüşüm $(0, 0)$ ile $(1, 0)$ noktalarını özdeşleştirir ve $\partial/\partial y$ vektörünü $-\partial/\partial y$ vektörüne çevirir. Bu yüzden bu eğrinin şeridi bir Möbius şerididir. Aynısı $y = \tfrac12$ için de geçerlidir, çünkü $-\tfrac12$ ile $\tfrac12$ birinci dönüşümle özdeşleştirilir.

$y = \tfrac14$ doğrusunun kapanması için $x$ yönünde $2$ uzunluğu gerekir, çünkü $1$ uzunluğundan sonra $y = -\tfrac14$ doğrusuna gider. $2$ uzunluğundan sonra normal vektör eski hâline döner, bu yüzden şerit bir dairesel halkadır. $x = 0$ doğrusu $y$ yönünde $1$ uzunluğundan sonra kapanır ve orada $\partial/\partial x$ kendisine geri döner. Onun şeridi de bir dairesel halkadır.
:::

## Bu bölümün soruları

Daha yüksek boyutlarda daha fazla normal demet vardır ve sorular aynıdır.

1. Her altmanifoldun, normal demetinin bir kopyası olan bir komşuluğu var mıdır? @sec:tubn-tubes bu soruya, kompakt olmayan bir altmanifold için de evet der.
2. Böyle iki komşuluk, bütün manifoldun bir hareketi farkıyla aynı mıdır? Bu, hareketler hakkında bir sorudur ve onu @sec:tubn-isotopy ile @sec:tubn-uniqueness yanıtlar.
3. Manifoldları tüplerin sınırları boyunca kesip parçaları başka bir biçimde yapıştırabilir miyiz? Yapıştırabiliriz ve sonuç iyi tanımlıdır (@sec:tubn-gluing, @sec:tubn-discs, @sec:tubn-corners).
4. Ayrık altmanifoldlardan oluşan bir aile neye benzer? @sec:tubn-ehresmann bir dönüşümün liflerini ele alır.
5. Tüp ne kadar kalın olabilir? @sec:tubn-computing verilen bir eğri ya da yüzey için bir sayı bulur.

Bir yüzeydeki çizim bir şeyi gizler. Kapalı bir şeridin iki ucu iki biçimde birleştirilebilir, çünkü $\mathrm{GL}_1(\mathbb{R})$ iki bileşenlidir ve kapalı bir şeridin bir tane dikişi vardır. Normal vektörleri bir düzlemde olan bir $S^2$ küresi üzerinde ise sonsuz sayıda yönlendirilmiş demet vardır: her Euler sayısı için bir tane (@ex:oint-clutching). Yüzeydeki eğri, uzun bir listenin ilk iki üyesini gösterir.

::: check chk:tubn-opening
1. Simit üzerindeki hangi eğrilerin şeridi bir Möbius şerididir?
2. Projektif düzlem, $S^2$'nin ekvatorunun görüntüsü olan $C$'yi içerir. $C$'nin şeridi hangisidir ve projektif düzlemin geri kalanı nedir?
3. $C$'nin şeridini $C$ boyunca kesin. İki durumun her birinde kaç parça elde edersiniz?
:::
