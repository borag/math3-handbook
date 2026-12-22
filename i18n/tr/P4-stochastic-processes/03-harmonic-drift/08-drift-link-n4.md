---
title: "Bağlantı: N4'teki Lyapunov fonksiyonları"
source: content/P4-stochastic-processes/03-harmonic-drift/08-drift-link-n4.md
source_hash: "fcdb8b32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, sürüklenme koşullarını N4'ün kararlılık teorisiyle karşılaştırır. Sonraki hiçbir şey buna bağlı değildir.

## Bir yörünge boyunca azalan fonksiyonlar {#sec:drift-lyapunov-link link=N4}

N4, bir $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ diferansiyel denkleminin çözümlerini bir $\mathbf{p}$ denge noktasının yakınında inceler. Bir $V$ [[lyapunov-function|Lyapunov fonksiyonu]] $\mathbf{p}$ dışında pozitiftir ve çözümler boyunca türevi olan $\dot V(\mathbf{x}) = \nabla V(\mathbf{x}) \cdot \mathbf{f}(\mathbf{x})$ en çok $0$'dır (@def:lyap-function). O zaman $\mathbf{p}$ kararlıdır (@thm:lyap-stability). $\mathbf{p}$'den uzakta $\dot V < 0$ ise $\mathbf{p}$'nin yakınındaki çözümler $\mathbf{p}$'ye yakınsar (@thm:lyap-asymptotic). Yöntemin özü, $\dot V$'nin çözümlere değil, yalnızca $\mathbf{f}$'ye ihtiyaç duymasıdır. Aynı biçimde $PV - V$ sürüklenmesi durağan dağılıma değil, yalnızca $P$ matrisine ihtiyaç duyar. Kısım 3.6'daki ölçütün ikinci adı bunu kaydeder.

Deterministik bir zincir, iki fikrin aynı olduğunu gösterir. $T : S \to S$ bir dönüşüm olsun ve $P(x, T(x)) = 1$ olsun. $x$'ten başlayan yol $x, T(x), T(T(x)), \ldots$ yörüngesidir ve $V$'nin $x$'teki sürüklenmesi $V(T(x)) - V(x)$'tir. $\dot V$'nin bir çözüm boyunca birim zamandaki değişim olması gibi, bu da $V$'nin bir adımdaki değişimidir. Bu değişim $F$ dışında en çok $-\varepsilon$ ise yörünge en çok $V(x)/\varepsilon$ adım sonra $F$'dedir, çünkü $V$, $0$'ın altına düşemez. @thm:drift-foster aynı şeyi rastgele bir yolun ortalama zamanı için söyler.

Rastgelelik üç şeyi değiştirir.

- Bir çözüm için $V$ her an azalır. Bir zincir için yalnızca ortalamada azalır ve tek bir adım çok yukarı çıkabilir. @fig:drift-opening (a) içinde sıra, sürüklenmesi $-0.2$ olduğu hâlde, tekrar tekrar yukarı sıçrar. Bu yüzden N4'ün yol üzerindeki argümanı işlemez ve onun yerini üst martingallerin yakınsaklığı alır.
- Zincir bir noktaya yerleşmez. Denge noktasının yerini sonlu bir $F$ kümesi alır ve sürüklenme koşulu $F$'nin içinde, $PV$'nin sonlu olması dışında, hiçbir şey söylemez. Bir limit noktası yerine bir limit dağılımı, yani $\pi$ durağan dağılımını elde ederiz.
- Sürüklenmenin büyüklüğü önemlidir. Kompakt bir kümedeki bir çözümün yakınsaması için $\dot V < 0$ yeter. Bir zincir için $0$ sürüklenmesi yine kalıcılık verir, ama sonlu bir ortalama dönüş zamanı, $V$'nin bir seçiminde bir $-\varepsilon$ sabitinin altında kalan bir sürüklenme gerektirir. $\rho = 1$ olan kuyruk iki hâli ayırır.

Yörüngelerinin hepsi $F$'ye ulaşan deterministik bir $T$ dönüşümü için $V(x)$, $x$'ten $F$'ye adım sayısı olsun. $F$ dışında her adımda tam $1$ azalır. @prop:drift-foster-converse önermesinde bu rolü $\mathbb{E}_x[\tau_F]$ ortalaması oynar: $F$ dışında ortalamada tam $1$ azalır.

| | Diferansiyel denklem (N4) | Sayılabilir bir küme üzerinde zincir |
| --- | --- | --- |
| $V$'nin değişimi | $\dot V = \nabla V \cdot \mathbf{f}$ | $PV - V$ sürüklenmesi |
| hedef | $\mathbf{p}$ denge noktası | sonlu bir $F$ kümesi |
| değişim en çok $0$ | $\mathbf{p}$ kararlıdır | kalıcı, $V$ sonsuza ıraksarsa |
| kesin azalma | $\mathbf{p}$'nin yakınındaki çözümler $\mathbf{p}$'ye yakınsar | pozitif kalıcı, en çok $-\varepsilon$ olan bir sürüklenme için |
| hız | $\dot V \le -cV$ gibi bir sınırdan | $PV \le \lambda V$ gibi bir sınırdan |
