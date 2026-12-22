---
title: Martingal yakınsaklığı
source: content/P3-probability-theory/11-martingale-convergence/index.md
source_hash: "d37dd8e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir torbada bir kırmızı ve bir mavi top var. Bir top çekiyoruz ve onu, kendi renginden bir top daha ekleyerek geri koyuyoruz. $n$ çekilişten sonra kırmızı topların oranı $M_n$ bir martingaldir (@ex:mart-polya). Go fonksiyonu `PolyaPath`, $1$ tohumuyla beş torba çalıştırır.

| çalıştırma | $M_{10}$ | $M_{100}$ | $M_{1000}$ | $M_{10^4}$ | $M_{10^5}$ |
| --- | --- | --- | --- | --- | --- |
| $1$ | $0.1667$ | $0.1961$ | $0.1248$ | $0.1181$ | $0.1253$ |
| $2$ | $0.7500$ | $0.6176$ | $0.5369$ | $0.5442$ | $0.5438$ |
| $3$ | $0.0833$ | $0.0980$ | $0.0858$ | $0.0929$ | $0.0893$ |
| $4$ | $0.9167$ | $0.6471$ | $0.6886$ | $0.6743$ | $0.6746$ |
| $5$ | $0.5000$ | $0.5000$ | $0.4970$ | $0.4971$ | $0.4954$ |

Her çalıştırma bir değere oturur, ama bu değer çalıştırmadan çalıştırmaya farklıdır. İlk çekilişler limiti belirler, sonraki çekilişler onu giderek daha az değiştirir. @fig:mconv-opening yirmi çalıştırmayı ve limitin dağılımını gösteriyor.

::: figure fig:mconv-opening {fig=p3-mconv-opening width=1.0 panels=2}
Bir kırmızı ve bir mavi topla başlayan Pólya torbası, numpy tohumu $1$. (a) Yirmi torbada kırmızı topların oranı $M_n$, $n \le 2000$ için. (b) $10\,000$ torbada $M_{2000}$ değerlerinin histogramı ve düzgün yoğunluk.
:::

Her çalıştırma yakınsar mı ve neden? Bu bölüm, $L^1$ içinde sınırlı bir martingalin hemen hemen kesin yakınsadığını ispatlar. İspat, bir yolun bir aralığı kaç kez geçtiğini sayar. Sonra limitin ne zaman ortalamada da geçerli olduğunu sorarız. Büyüyen bilgi üzerine Lévy teoremlerini, yeniden 0-1 yasalarını, güçlü büyük sayılar yasasının üçüncü bir ispatını ve çarpım ölçüleri üzerine Kakutani teoremini elde ederiz.

Go örnekleri, Go'nun `rand.New(rand.NewPCG(s, 2026))` üreteci için bir $s$ tohumu verir. Şekil programları numpy üretecini kullanır, bu yüzden örneklemleri Go örneklerininkinden farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yolun yukarı geçişlerini saymak ve bir alt martingal için bunların ortalamasını sınırlamak;
- $L^1$ içinde sınırlı bir alt martingalin hemen hemen kesin yakınsadığını ispatlamak ve bunu torbalara, rastgele yürüyüşlere ve dallanma süreçlerine uygulamak;
- bir martingalin $L^1$ içinde ya da $L^p$ içinde yakınsayıp yakınsamadığına karar vermek ve isteğe bağlı durdurma için düzgün integrallenebilirliği kullanmak;
- $\mathbb{E}[X \mid \mathcal{F}_n]$ ifadesinin $\mathbb{E}[X \mid \mathcal{F}_\infty]$ değerine yakınsadığını ispatlamak ve Lévy ile Kolmogorov 0-1 yasalarını türetmek;
- güçlü büyük sayılar yasasını geriye doğru bir martingalle ispatlamak;
- iki sonsuz çarpım dağılımının denk mi yoksa tekil mi olduğuna karar vermek.

## Ön koşullar

P1'den dallanma süreçlerini (Bölüm 9) bilmeniz gerekir. N6'dan yakınsaklık teoremlerini (Bölüm 6), Radon-Nikodym teoremini (Bölüm 9) ve Lebesgue türev teoremini (Bölüm 10) bilmeniz gerekir. Bu ciltten düzgün integrallenebilirliği ve Vitali teoremini (Bölüm 2), 0-1 yasalarını (Bölüm 3), koşullu beklenen değerleri (Bölüm 9) ve isteğe bağlı durdurmalı martingalleri ile Doob eşitsizliklerini (Bölüm 10) bilmeniz gerekir.
