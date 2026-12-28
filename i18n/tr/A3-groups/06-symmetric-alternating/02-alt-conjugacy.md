---
title: Devir tipi ve eşlenik sınıfları
source: content/A3-groups/06-symmetric-alternating/02-alt-conjugacy.md
source_hash: "8d880400"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:alt-cycle-decomposition ile verilen ayrışım, her permütasyona bir biçim kazandırır: her uzunlukta kaç devir olduğu. Eşleme biçimi korur ve yalnızca noktaların adlarını değiştirir. Bu kısım, eşlemenin koruduğu tek şeyin bu biçim olduğunu gösterir ve her biçimdeki permütasyonları sayar.

## Devir tipi

::: definition def:alt-cycle-type (Devir tipi)
$\sigma \in S_n$ olsun. $\sigma$'nın devirlerinin uzunluklarını azalan sırayla yazın ve her sabit noktayı uzunluğu 1 olan bir devir sayın. Toplamı $n$ olan bu pozitif tam sayı listesine $\sigma$'nın **devir tipi** (cycle type) denir. Onu $4 + 3 + 2$ gibi bir toplam olarak yazarız.
:::

::: lean def:alt-cycle-type
:::

@fig:alt-cycle-arrows içindeki permütasyonun devir tipi $4 + 3 + 2$'dir. $S_5$ içindeki bir transpozisyonun devir tipi $2 + 1 + 1 + 1$'dir. Toplamı $n$ olan ve azalan sırayla yazılmış pozitif tam sayı listesi, $n$ sayısının bir bölüntüsüdür. $n$'nin her bölüntüsü bir permütasyonun devir tipidir: $1, 2, \dots, n$ sayılarını verilen uzunluklarda ardışık bloklara bölün ve her bloğu bir devir olarak döndürün. 5 sayısının yedi bölüntüsü vardır ve bunlar @fig:alt-classes-s5 içindeki yedi kutudur. Devir tipi, @prop:grp-permutation-order gereğince mertebeyi verir: mertebe, parçaların en küçük ortak katıdır.

## Eşleme noktaları yeniden adlandırır

@ex:hom-conjugate-permutations, $S_n$ içindeki eşlenikler için kuralı buldu. $\tau(i) = j$ ise $\sigma\tau\sigma^{-1}$, $\sigma(i)$ noktasını $\sigma(j)$ noktasına gönderir. Yani $\sigma\tau\sigma^{-1}$ permütasyonunun ok resmi, $\tau$ resminde her $i$ etiketinin yerine $\sigma(i)$ konmuş hâlidir:
$$ \sigma\,(a_1\ a_2\ \dots\ a_k)\,\sigma^{-1} = (\sigma(a_1)\ \sigma(a_2)\ \dots\ \sigma(a_k)) . $$ {#eq:alt-relabel}
Ayrık devirlerin çarpımında @eq:alt-relabel kuralını her çarpana uygularız, çünkü $\sigma(c_1 c_2)\sigma^{-1} = (\sigma c_1 \sigma^{-1})(\sigma c_2 \sigma^{-1})$. @fig:alt-conjugate-relabel bu kuralı $\tau = (1\ 2\ 3)(4\ 5)$ ve $\sigma = (1\ 4)(2\ 5)$ için gösteriyor.

::: figure fig:alt-conjugate-relabel {fig=a3-alt-conjugate-relabel width=0.85}
Yeniden adlandırma olarak eşleme. Solda: iki halka olarak $\tau = (1\ 2\ 3)(4\ 5)$. Sağda: $\sigma = (1\ 4)(2\ 5)$ için her $i$ etiketinin yerine $\sigma(i)$ konmuş aynı halkalar. Sonuç $\sigma\tau\sigma^{-1} = (4\ 5\ 3)(1\ 2)$ olur ve devir tipi yine $3 + 2$'dir.
:::

::: theorem thm:alt-conjugacy ($S_n$ içinde eşlenik olma)
$S_n$ içindeki iki permütasyon, ancak ve ancak devir tipleri aynıysa eşleniktir. Yani $S_n$'nin eşlenik sınıfları $n$'nin bölüntüleriyle eşleşir.
:::

::: proof
$\rho = \sigma\tau\sigma^{-1}$ ise @eq:alt-relabel gereğince $\rho$'nun devirleri, $\tau$'nun yeni etiketli devirleridir ve uzunlukları aynıdır. $\rho$'nun sabit noktaları, $\tau$'nun sabit noktalarının $\sigma$ altındaki görüntüleridir. Yani $\rho$ ve $\tau$ aynı devir tipine sahiptir.

Tersine, $\tau$ ve $\rho$ aynı devir tipine sahip olsun. $\tau$'nun devirlerini, sabit noktalar dâhil, en uzundan başlayarak bir satırda art arda yazın. $\rho$'nun devirlerini de onların altına aynı biçimde yazın; böylece $\rho$'nun her devri, aynı uzunluktaki bir $\tau$ devrinin altında durur. $1, \dots, n$ sayılarının her biri her satırda bir kez görünür. $\sigma$, üst satırdaki her sayıyı altındaki sayıya gönderen permütasyon olsun. O zaman $\sigma$, $\tau$'nun her $(a_1\ \dots\ a_k)$ devrini altındaki $(\sigma(a_1)\ \dots\ \sigma(a_k))$ devrine gönderir, dolayısıyla @eq:alt-relabel gereğince $\sigma\tau\sigma^{-1} = \rho$ olur.
:::

::: lean thm:alt-conjugacy
:::

Örneğin $S_5$ içinde $\tau = (1\ 2\ 3)(4\ 5)$ ve $\rho = (2\ 5\ 4)(1\ 3)$ olsun. Şöyle yazın:
$$ \begin{matrix} (1 & 2 & 3) & (4 & 5) \\ (2 & 5 & 4) & (1 & 3) \end{matrix} $$
ve $\sigma$'yı okuyun: $1 \mapsto 2$, $2 \mapsto 5$, $3 \mapsto 4$, $4 \mapsto 1$, $5 \mapsto 3$. Böylece $\sigma = (1\ 2\ 5\ 3\ 4)$ ve $\sigma\tau\sigma^{-1} = \rho$ olur. $\rho$'yu başka biçimlerde yazmak başka $\sigma$'lar verir. 3-devri 5'ten başlatıp $(5\ 4\ 2)$ yazmak ikinci bir $\sigma$ verir. @exr:alt-conjugators hepsini sayar.

## Bir sınıfın büyüklüğü

Verilen bir devir tipindeki permütasyonları saymak için bir şablonu doldurun. $S_5$ içinde $3 + 2$ tipi için şablon $(\cdot\ \cdot\ \cdot)(\cdot\ \cdot)$ olur. $1, \dots, 5$ sayılarını beş yere yazmanın $5! = 120$ yolu vardır. Bu tipteki her permütasyon $3 \cdot 2 = 6$ doldurmadan gelir, çünkü 3-devri 3 noktasından herhangi birinde, transpozisyon da 2 noktasından herhangi birinde başlayabilir. Yani $3 + 2$ tipinde $120/6 = 20$ permütasyon vardır. Birkaç devrin uzunluğu aynıysa, doldurmalar, devirleri bütün olarak birbirleriyle de değiş tokuş edebilir.

::: proposition prop:alt-class-size (Bir sınıfın büyüklüğü)
$n$'nin bir bölüntüsünde, $k = 1, \dots, n$ için $k$'ye eşit $m_k$ parça olsun. $S_n$ içinde bu devir tipine sahip permütasyonların sayısı şudur:
$$ \frac{n!}{\prod_{k} k^{m_k}\, m_k!} . $$ {#eq:alt-class-size}
Bu tipteki her permütasyonun merkezleyeninin $\prod_k k^{m_k} m_k!$ elemanı vardır.
:::

::: proof
Her $k$ için uzunluğu $k$ olan $m_k$ boş devirli bir şablon yapın; sabit noktalar uzunluğu 1 olan devirler olarak dâhildir. $n$ yeri $1, \dots, n$ ile $n!$ yolun hepsinde doldurmak, bu tipteki her permütasyonu verir. @thm:alt-cycle-decomposition içindeki teklik uyarınca iki doldurma, ancak ve ancak yalnızca bazı devirlerin başlangıç noktaları ve eşit uzunluktaki devirlerin sırası bakımından farklıysa aynı permütasyonu verir. Uzunluğu $k$ olan her devrin $k$ başlangıç noktası vardır ve uzunluğu $k$ olan $m_k$ devir $m_k!$ sırayla dizilebilir. Böylece her permütasyon tam olarak $\prod_k k^{m_k} m_k!$ doldurmadan gelir ve bu @eq:alt-class-size sonucunu verir. @thm:alt-conjugacy gereğince bu tipteki permütasyonlar tek bir eşlenik sınıfı oluşturur ve @prop:act-class-size gereğince büyüklüğü $[S_n : C_{S_n}(\sigma)]$'dır. Yani $|C_{S_n}(\sigma)| = \prod_k k^{m_k} m_k!$ olur.
:::

::: lean prop:alt-class-size
:::

$S_5$ için yedi bölüntü, @fig:alt-classes-s5 içindeki sınıfları verir. Büyüklükleri şu toplamı verir:
$$ 1 + 10 + 15 + 20 + 20 + 30 + 24 = 120 . $$
Örneğin $2 + 2 + 1$ tipinde $m_2 = 2$ ve $m_1 = 1$ olduğundan sınıfında $120/(2^2 \cdot 2! \cdot 1) = 15$ eleman vardır. 5-devirlerin sınıfında $120/5 = 24$ eleman vardır. @fig:act-classes-s4 içindeki $S_4$ sınıfları aynı formülden çıkar.

::: figure fig:alt-classes-s5 {fig=a3-alt-classes-s5 width=1.0}
$S_5$'in yedi eşlenik sınıfı, 5'in her bölüntüsü için bir tane. Her kutu devirlerin biçimini, sınıfın büyüklüğünü ve elemanlarının mertebesini gösterir. Gölgeli dört sınıf çift permütasyonlardan oluşur (@sec:alt-sign); birlikte 60 eleman içerirler.
:::

::: example ex:alt-centralizer (Bir merkezleyen)
$S_5$ içinde $(1\ 2\ 3)$ elemanının sınıfı $3 + 1 + 1$ tipindedir ve $120/(3 \cdot 1 \cdot 2!) = 20$ elemanı vardır. Yani merkezleyeninin $120/20 = 6$ elemanı vardır. Altısını bulmak kolaydır: $(1\ 2\ 3)$'ün kuvvetleri onunla değişmelidir, ondan ayrık olan $(4\ 5)$ de öyle. Böylece merkezleyen $\{ (1\ 2\ 3)^i (4\ 5)^j : 0 \leq i \leq 2,\ 0 \leq j \leq 1 \}$ kümesidir ve $(1\ 2\ 3)(4\ 5)$ tarafından üretilen, mertebesi 6 olan devirli bir gruptur.
:::

::: check chk:alt-conjugacy
1. $(1\ 2)(3\ 4\ 5)$ ve $(1\ 4\ 2)(3\ 5)$ permütasyonları $S_5$ içinde eşlenik midir? Birinciyi ikinciye eşleyen bir $\sigma$ bulun.
2. $S_6$ içinde kaç tane 4-devir vardır?
3. $S_4$ içinde $(1\ 2)(3\ 4)$ elemanının merkezleyeninin kaç elemanı vardır? Hepsini listeleyin.
:::
