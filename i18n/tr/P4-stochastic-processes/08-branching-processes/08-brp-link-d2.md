---
title: "Bağlantılar: D2'deki rastgele ağaçlar ve N4'teki SIR modeli"
source: content/P4-stochastic-processes/08-branching-processes/08-brp-link-d2.md
source_hash: "40fa7c57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bu bölümün sonuçlarını başka kitapların iki bölümüyle karşılaştırır. Sonraki hiçbir şey ona dayanmaz.

## Galton-Watson ağaçları ve Lagrange tersinmesi {#sec:brp-trees-link link=D2}

D2 Bölüm 12 aynı soylara rastgele düzlem ağaçları olarak, yani [[galton-watson-tree|Galton-Watson ağaçları]] olarak bakar. Sonlu bir $t$ düzlem ağacının olasılığı, $c(v)$, $v$ düğümünün çocuk sayısı olmak üzere, $\prod_v p_{c(v)}$'dir (@eq:lgi-gw-probability). Bu, @lem:brp-spine lemmasının ispatındaki çarpımdır, ama sonlu bir ağacın bütünü için.

$G(x) = \sum_n \mathbb{P}(N = n) x^n$ olsun. Kurucu 1 sayılır ve her çocuğun kendi bağımsız toplamı vardır, dolayısıyla
$$ G(x) = x f(G(x)) . $$ {#eq:brp-progeny-gf}
D2, $f$ için $\phi$ ve $G$ için $T$ yazar. Lagrange'ın formülü (@thm:lgi-lagrange-inversion) bu denklemi katsayılarla çözer: $[x^n] G$, $f(w)^n$'deki $w^{n-1}$'in katsayısının $\frac1n$ katıdır. Bu katsayı $\mathbb{P}(S_n = n - 1)$'dir, dolayısıyla formül @prop:brp-dwass önermesidir ve D2 onu @thm:lgi-dwass olarak ifade eder. İki ispat farklı olgular kullanır. Burada $\xi_i$'ler değiştirilebilirdir ve yalnız bir döngüsel kaydırma iyidir. Orada bir kuvvet serisinin katsayıları karşılaştırılır.

Bağlantı iki yönde de işler. $p_k = 2^{-k-1}$ geometrik dağılımı için $n$ düğümlü bir düzlem ağacının $n - 1$ kenarı vardır, dolayısıyla olasılığı $2^{-(n-1) - n}$'dir. Bu yalnızca $n$'ye bağlıdır. Demek ki $N = n$ verildiğinde ağaç, $n$ düğümlü bütün düzlem ağaçları arasında düzgün dağılımlıdır ve ağaçların sayısı hakkındaki bir soru bir dallanma süreci hakkındaki bir soruya dönüşür.

## SIR modeli {#sec:brp-sir-link link=N4}

N4 Bölüm 9 bir salgını, duyarlı, enfekte ve iyileşmiş kişilerin $S$, $I$ ve $R$ oranları için diferansiyel denklemlerle betimler (@eq:lzn-sir). Orada da tek bir sayı belirler: $\rho = \gamma/\beta$ ile enfekte oranı, $S > \rho$ olduğu sürece büyür. Başlangıçta $S \approx 1$'dir, dolayısıyla koşul $1/\rho > 1$'dir ve $1/\rho = \beta/\gamma$ tek bir kişinin yaptığı ortalama bulaştırma sayısıdır. Bu, $R_0$'dır.

@ex:lzn-sir örneğinin ilk integrali, son $S_\infty$ oranı için $S_\infty - \rho \ln S_\infty = 1 - \rho \ln S_0$ verir. Neredeyse hiç enfekte kişi olmayan bir başlangıç için, yani $S_0 \to 1$ iken, bu $S_\infty = e^{-(1 - S_\infty)/\rho}$ olur. $z = 1 - S_\infty$ ile bu, @eq:brp-final-size denklemidir. $\rho = \frac13$ ve $S_0 = 0.99$ için N4 $S_\infty = 0.0588$ bulur ve $R_0 = 3$ için tükenme olasılığı $0.0595$'tir.

Demek ki iki model büyük bir salgın hakkında uyuşur. Başlangıçta farklıdırlar. $R_0 > 1$ ise ve başka neredeyse herkes duyarlıysa, diferansiyel denklemler enfekte oranının her küçük pozitif değerden büyümesine izin verir. Onlar çok sayıda enfekte kişi üzerinden ortalamaları betimler. Yalnızca birkaç kişi varken şans belirler ve denklemler iyi bir betimleme olmadan önce salgın $q$ olasılıkla biter.
