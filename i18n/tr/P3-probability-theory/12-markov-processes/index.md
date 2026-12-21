---
title: Markov süreçleri
source: content/P3-probability-theory/12-markov-processes/index.md
source_hash: "454f4752"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\varepsilon_1, \varepsilon_2, \ldots$ bağımsız standart normal değişkenler olsun ve $X_0 = 0$ iken $X_{n+1} = a X_n + \varepsilon_{n+1}$ olsun. Bu, zaman serilerindeki AR(1) zinciridir. Go dilindeki `AR1Path` fonksiyonu onu $1$ tohumuyla çalıştırır.

| $a$ | $X_{10}$ | $X_{100}$ | $X_{1000}$ |
| --- | --- | --- | --- |
| $0.5$ | $0.1632$ | $-0.6395$ | $1.2199$ |
| $1$ | $0.8219$ | $3.8759$ | $19.2020$ |

$a = 0.5$ için değerler $0$ yakınında kalır. $10^6$ adım boyunca $X_n$ ve $X_n^2$ değerlerinin zaman ortalamaları $-0.0003$ ve $1.3325$'tir, yani $0$ ve $\frac43$ değerlerine yakındır. $a = 1$ için zincir, adımları normal dağılımlı bir rastgele yürüyüştür ve uzaklaşıp gider. @fig:mkv-opening her $a$ için beş yol gösterir.

::: figure fig:mkv-opening {fig=p3-mkv-opening width=1.0 panels=2}
$X_0 = 0$ iken $X_{n+1} = a X_n + \varepsilon_{n+1}$ AR(1) zincirinin beş yolu, $200$ adım için, numpy $1$ tohumuyla. (a) $a = 0.5$ için yollar $0$ çevresinde bir bant içinde kalır. (b) $a = 1$ için $\sqrt{n}$ gibi yayılırlar.
:::

P1, Bölüm 12'deki zincir sayılabilir bir küme üzerinde yaşar ve adımlarını bir matris verir. Burada durum uzayı gerçek sayı doğrusudur ve her $x$ durumunun bir sonraki durum için bir $\mathcal{N}(ax, 1)$ dağılımı vardır. Matrisin yerini ne alır, zincir hangi dağılıma yerleşir ve zincir tek bir rastgele dizi olarak var olur mu? Bu bölüm bu soruları çekirdeklerle yanıtlar. Sonra zamanın bir süreklilik içinde akmasına izin verir: Poisson süreci rastgele zamanlardaki varışları sayar, zincirler üstel kalma süreleri sonrasında sıçrar ve bir kuyruk büyüyüp küçülür.

Go örnekleri, Go'nun `rand.New(rand.NewPCG(s, 2026))` üreteci için bir $s$ tohumu belirtir. Şekil programları numpy üretecini kullanır, bu yüzden örnekleri Go örneklerinin örneklerinden farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- genel bir durum uzayı üzerindeki bir zinciri bir Markov çekirdeğiyle betimlemek ve çekirdeklerin fonksiyonlara ve dağılımlara etkimesini sağlamak;
- bir zincirin yol uzayı üzerindeki dağılımını kurmak ve Markov özelliğini sabit zamanlarda ve durma zamanlarında kullanmak;
- ulaşma olasılıklarını bir martingal yardımıyla harmonik fonksiyonlardan bulmak;
- Poisson sürecini üstel aralıklardan kurmak, sayımlarının Poisson dağılımlı ve artımlarının bağımsız olduğunu ispatlamak, ve bu tür süreçleri seyreltmek ve birleştirmek;
- sürekli zamanlı bir zinciri Q-matrisiyle betimlemek, $e^{tQ}$ ve durağan dağılımı hesaplamak ve zinciri simüle etmek;
- bir doğum-ölüm zincirinin durağan dağılımını bulmak ve bunu M/M/1 kuyruğuna uygulamak.

## Ön koşullar

P1'den sayılabilir bir küme üzerindeki Markov zincirlerini (Bölüm 12), Poisson dağılımını (Bölüm 5) ve üstel dağılımı (Bölüm 6) bilmeniz gerekir. A1'den matris üstelini (Bölüm 9) bilmeniz gerekir. N6'dan π-λ teoremini (Bölüm 2), basit fonksiyonları (Bölüm 4) ve monoton ve baskın yakınsaklık teoremlerini (Bölüm 6) bilmeniz gerekir. Bu ciltten Kolmogorov'un genişleme teoremini (Bölüm 3), zayıf yakınsamayı ve karakteristik fonksiyonları (Bölüm 5 ve 6), olasılık çekirdeklerini (Bölüm 9) ve durma zamanlarını ve isteğe bağlı durdurmayı (Bölüm 10) bilmeniz gerekir.
