---
title: Sözde rastgele sayılar
source: content/P1-probability/13-simulation/01-sim-generators.md
source_hash: "bd23462c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki her yöntem, düzgün sayılardan oluşan bir kaynakla başlar. Bir bilgisayar bir programı izler ve bir program aynı girdi için aynı çıktıyı verir. Bu yüzden bir bilgisayar yazı tura atamaz. Yapabileceği şey, bağımsız düzgün sayılar için aklımıza gelen testleri geçen uzun bir sayı dizisi hesaplamaktır. Bu kısım böyle bir üretecin ne olduğunu, ne olmadığını ve Go'nun bir üreteci nasıl sağladığını anlatır.

## Üreteçler

::: definition def:pseudorandom-generator (Sözde rastgele üreteç)
Bir **sözde rastgele üreteç** (pseudorandom generator), durumların sonlu bir $\Sigma$ kümesinden, adım adı verilen bir $f : \Sigma \to \Sigma$ dönüşümünden ve çıktı adı verilen bir $g : \Sigma \to [0, 1)$ dönüşümünden oluşur. Tohum adı verilen bir $s_0$ durumundan başlayarak $s_{k+1} = f(s_k)$ durumlarını hesaplar ve $k = 1, 2, \dots$ için $u_k = g(s_k)$ sayılarını döndürür.
:::

Tanımda olasılık yoktur. $u_1, u_2, \dots$ sayıları, tohumun verdiği sabit bir dizidir. Bir üreteç, sorduğumuz sorular için dizi bağımsız düzgün değişkenlerden alınmış bir örneklem gibi davrandığında iyidir. Belirli bir üretecin bu anlamda iyi olduğunu söyleyen bir teorem yoktur. Bazı üreteçlerin kötü olduğunu söyleyen teoremler vardır ve @sec:sim-testing kısmında bunlardan biri ispatlanıyor.

Sonlu $\Sigma$ kümesinin ilk bir sonucu vardır.

::: proposition prop:sim-period (Her üreteç yinelenir)
Bir üretecin $|\Sigma| = N$ durumu olsun. O zaman her tohum için $0 \le \mu < \mu + \lambda \le N$ koşulunu sağlayan öyle $\mu$ ve $\lambda$ tam sayıları vardır ki, her $k \ge \mu$ için $s_{k + \lambda} = s_k$ olur. Yani çıktı, $\mu$ anından sonra $\lambda \le N$ periyoduyla periyodiktir.
:::

::: proof
$s_0, s_1, \dots, s_N$ olmak üzere $N + 1$ durum, $N$ elemanlı bir kümede bulunur. Güvercin yuvası ilkesine göre bunlardan ikisi eşittir: $\mu + \lambda \le N$ olacak biçimde $\mu \ge 0$ ve $\lambda \ge 1$ için $s_\mu = s_{\mu + \lambda}$. Adım bir dönüşümdür, bu yüzden $s_{\mu + 1} = f(s_\mu) = f(s_{\mu + \lambda}) = s_{\mu + \lambda + 1}$ olur. Tümevarımla her $k \ge \mu$ için $s_{k + \lambda} = s_k$ bulunur. $u_k = g(s_k)$ çıktıları da aynı biçimde yinelenir.
:::

Böyle $\lambda$ sayılarının en küçüğüne, üretecin bu tohumdan başlayan [periyot]{.idx} denir. Periyottan daha fazla sayı kullanan bir simülasyon aynı sayıları iki kez kullanır ve bu durumda hata çubukları yanlış olur. İyi bir üretecin periyodu her kullanımın çok ötesindedir: aşağıdaki Go üreteçlerinin periyodu $2^{128}$ ya da daha büyüktür.

## Doğrusal kongrüans üreteçleri

Elektronik bilgisayarlardaki ilk üreteçler, John von Neumann'ın orta kare yöntemi ve Derrick Lehmer'in (1949) doğrusal kongrüans üreteçleriydi [@vonneumann1951; @lehmer1951]. İkinci tür, sonraki birçok üreteç için bir modeldir. Bir $m$ modülü, bir $a$ çarpanı ve bir $c$ artışı seçin ve şunu yazın:
$$ x_{k+1} = (a x_k + c) \bmod m , \qquad u_k = \frac{x_k}{m} . $$ {#eq:sim-lcg}
Durum, $x_k \in \{0, 1, \dots, m - 1\}$ tam sayısıdır, bu yüzden periyot en çok $m$ olur.

Doğrusal kongrüans üreteçlerinin daha derin bir sorunu vardır. Ardışık çıktılar doğrusal bir bağıntıyla birbirine bağlıdır, bu yüzden $(u_k, u_{k+1}, u_{k+2})$ noktaları az sayıda düzlem üzerinde yer alır. George Marsaglia bunu 1968'de ispatladı [@marsaglia1968]. IBM bilgisayarlarının 1960'larda kullandığı RANDU üreteci için yalnızca 15 düzlem vardır. @sec:sim-testing kısmında bunu ispatlıyor ve düzlemleri gösteriyoruz.

## Go'nun üreteçleri

Go'nun 2024'te sunulan `math/rand/v2` paketi iki üreteç sunar. İkisi de @def:pseudorandom-generator tanımını karşılar.

- `PCG` 128 bitlik bir duruma ve $m = 2^{128}$ olan bir doğrusal kongrüans üretecinin adımına sahiptir. Çıktısı durumu doğrudan döndürmez: yüksek bitleri kaydırmalar ve çarpmalarla düşük bitlere karıştırır. Bu, Melissa O'Neill'in (2014) PCG ailesidir [@oneill2014]. Periyot $2^{128}$'dir.
- `ChaCha8`, 8 turlu ChaCha akış şifresinden kurulmuştur. PCG'den yavaştır ama anahtarlar ve parolalar için güvenlidir. Paketin `rand.Float64()` gibi üreteç gerektirmeyen fonksiyonları, işletim sisteminden alınan bir tohumla bir `ChaCha8` üreteci kullanır.

Bir program bir tohumdan bir üreteç yapar ve ondan sayı ister. Bu kitabın örneklerinde `rand.New(rand.NewPCG(1, 2026))`, 1 ve 2026 tohum sözcükleriyle bir PCG üreteci yapar. İlk `Float64` değeri $0.864402$'dir ve her bilgisayarda ve her çalıştırmada aynıdır.

Bitler adilse, `Float64` yöntemi $0 \le j < 2^{53}$ için $j / 2^{53}$ biçimindeki $2^{53}$ sayının her birini aynı olasılıkla döndürür. 0 değeri gelebilir, 1 değeri gelemez. @pit:cl-log-zero uyarısında belirtildiği gibi, 0 değeri $-\ln U$ gibi formüller için önemlidir.

## Tohumlar ve yeniden üretilebilirlik

Sabit tohumlu bir simülasyon belirlenimci bir programdır. Yeniden çalıştırırsanız aynı sayıları, aynı kestirimleri ve aynı hataları verir. Bu büyük bir avantajdır. Bir test tohumu sabitleyip kesin sayıları kontrol edebilir ve bir okuyucu bu kitaptaki bir hesabı tekrarlayıp metindeki sayıları elde edebilir. Go örneklerinin bütün testleri tohumlarını sabitler.

Sabit bir tohumun bir bedeli vardır: bir çalıştırma bir örneklemdir. Bir kestirimin değişimini görmek için simülasyonu birkaç tohumla çalıştırın ya da tek bir uzun çalıştırma ile @sec:sim-monte-carlo kısmındaki hata çubuklarını kullanın. Tohumu asla sonuca baktıktan sonra seçmeyin. Güzel bir yanıt veren tohum, tek elemanlı yanlı bir örneklemdir.

## Bir üretecin ne olmadığı

Sözde rastgele bir dizi rastgele değildir ve olasılık teoremleri ona doğrudan uygulanmaz. Bu bölüm bir idealleştirmeyle çalışır.

::: remark rem:sim-ideal (İdeal üreteç)
Bundan sonra bir programın, her biri $(0, 1)$ üzerinde düzgün olan bağımsız rastgele değişkenlerden oluşan bir $U_1, U_2, \dots$ dizisi çekebildiğini varsayarız. Bu bölümdeki her teorem bu ideal dizi hakkında bir teoremdir. Üreteç ideal diziyi taklit ettiği ölçüde bir program için de geçerlidir ve @sec:sim-testing kısmında bunu sınıyoruz.
:::

Yani bir simülasyonun iki türlü hatası vardır. Birincisi, @thm:monte-carlo-error teoreminin ölçtüğü, sonlu bir örneklemin rastgele hatasıdır. İkincisi modelin hatasıdır: kötü bir üreteç ya da hatalı bir örnekleyici. İkinci tür hata daha çok örnekle küçülmez ve onu yalnızca testler bulur.

::: check chk:sim-generators
1. $x_{k+1} = (5 x_k + 1) \bmod 8$ üretecini 0 tohumundan çalıştırın. Periyodu kaçtır?
2. Bir üretecin durumu 32 bittir. Bir simülasyon $10^{10}$ sayıya ihtiyaç duyuyor. Ne ters gider?
3. Go örneklerinin testleri tohumu neden sabitler ve sabit bir tohum neyi göstermez?
:::
