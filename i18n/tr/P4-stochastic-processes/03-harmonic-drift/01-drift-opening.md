---
title: "Bir kuyruk ne kadar uzağa gider"
source: content/P4-stochastic-processes/03-harmonic-drift/01-drift-opening.md
source_hash: "53f179f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tezgâhta tek bir sunucu çalışıyor. Her birim zamanda, bekleyen biri varsa, bir müşteriye hizmet verir. Aynı süre içinde yeni müşteriler gelir ve sayıları bir Poisson dağılımına sahiptir. Uzun bir süre sonra sıra ne kadar uzundur ve hiç yeniden boşalır mı?

$X_n$, $n$ anındaki müşteri sayısı olsun ve $A_1, A_2, \ldots$ varış sayıları olsun; bunlar bağımsızdır ve dağılımları, ortalaması $\rho > 0$ olan Poisson dağılımıdır. Bu bölümün kuyruğu, $\mathbb{N} = \{0, 1, 2, \ldots\}$ üzerinde şu zincirdir:
$$ X_{n+1} = \max(X_n - 1, 0) + A_{n+1} . $$ {#eq:drift-queue}
Birim zamandaki varışların $\rho$ ortalaması, sunucunun yüküdür. Bu türden kuyruklar, Kısım 3.6'daki, Foster'ın adını taşıyan ölçüte yol açtı [@foster1953].

@fig:drift-opening üç yükün her biri için birer yol gösterir.

::: figure fig:drift-opening {fig=p4-drift-opening width=1.0 panels=3}
@eq:drift-queue kuyruğunun $0$'dan başlayan, $10^4$ adımlık birer yolu, üç yük için. Düşey ölçekler farklıdır. (a) $\rho = 0.8$ için sıra hiçbir zaman $18$'den uzun değildir. (b) $\rho = 1$ için $172$'ye ulaşır. (c) $\rho = 1.2$ için $1899$'da biter.
:::

$\rho = 0.8$ olan yol, zamanın yaklaşık $\%20$'sinde $0$'dadır. $\rho = 1.2$ olan yol her adımda yaklaşık $0.2$ büyür. $\rho = 1$ olan yol hakkında karar vermek zordur. Bu çalıştırmada yol son kez $611$. adımda $0$'dadır ve $10^4$ adım sonra $145$'tedir. Hiç geri gelir mi? Hiçbir simülasyon bunu yanıtlayamaz.

Zincir indirgenemezdir. $e^{-\rho} > 0$ olasılıkla kimse gelmez ve o zaman sıra $1$ kısalır. $0$'dan başlayınca her uzunluğun bir adımda pozitif bir olasılığı vardır. Demek ki zincir geçici, sıfır kalıcı ya da pozitif kalıcıdır (@sec:cmc-positive).

Bir hâl güçlü yasadan çıkar. $X_n \ge 1$ iken sıra $A_{n+1} - 1$ kadar, $0$'da ise $A_{n+1}$ kadar değişir. Dolayısıyla
$$ X_n \ge X_0 + \sum_{i=1}^{n} (A_i - 1) , $$ {#eq:drift-queue-below}
ve sıra $n$ anından önce hiç boş kalmadığı sürece eşitlik vardır. @prop:slaw-iid-truncation gereğince toplamın $n$'ye oranı $\rho - 1$'e yakınsar. $\rho > 1$ ise hemen hemen kesin olarak $X_n \to \infty$ olur ve zincir geçicidir.

$\rho \le 1$ için bu argüman hiçbir şey söylemez. Bölüm 2'nin yöntemi bir $\lambda$ değişmez ölçüsünü, yani
$$ \lambda(y) = \lambda(0) \, e^{-\rho} \frac{\rho^y}{y!} + \sum_{x=1}^{y+1} \lambda(x) \, e^{-\rho} \frac{\rho^{y - x + 1}}{(y - x + 1)!} , \qquad y \ge 0 , $$
denkleminin bir çözümünü, sonra da onun toplam kütlesini ister. $\lambda(1), \lambda(2), \ldots$ değerlerini sırayla hesaplayabiliriz, ama toplamlar basit bir formüle indirgenmez.

Başka bir yol tutuyoruz. Bir $x \ge 1$ durumundan sonraki durumun ortalaması $x - 1 + \rho$'dur. Demek ki $V(x) = x$ fonksiyonu bir adımda ortalama $\rho - 1$ kadar değişir. $\rho < 1$ için sıra aşağıya doğru sabit bir çekime sahiptir ve boşalması için $x/(1 - \rho)$ zaman bekleriz. $\rho = 1$ için çekim $0$'dır. Sonraki kısımlar bunu, seçebileceğimiz $V$ fonksiyonları için, ispatlara çevirir. Kısım 3.2 ve 3.3 durumun fonksiyonlarını martingallere bağlar, Kısım 3.4 ve 3.5 geçiciliğe ve kalıcılığa karar verir, Kısım 3.6 ise kuyruğa geri döner.

::: check chk:drift-opening
1. $\rho = 0.8$ için, $X_0 = 0$'dan ve $X_0 = 7$'den başlayınca $X_1$'in ortalamasını bulun.
2. Her müşterinin iki birim zamana ihtiyacı olduğunu ve $A_{n+1}$'in yine bir birim zamandaki varışların sayısı olduğunu varsayın. Sunucunun yükü nedir?
3. @eq:drift-queue-below neden $\rho < 1$ olan kuyruğun kalıcı olduğunu göstermez?
:::
