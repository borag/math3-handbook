---
title: Uzun süreli davranış
source: content/C1-numerical-analysis/10-one-step-methods/07-osm-long-time.md
source_hash: "24200a1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:osm-convergence hatayı sabit bir $[t_0, T]$ aralığında sınırlar ve bu sınır $e^{\Lambda T}$ gibi büyür. Gezegenlerin yörüngeleri, bir simülasyondaki moleküller ve @fig:osm-pendulum içindeki sarkaç binlerce periyot boyunca izlenmelidir. Bu kadar uzun sürelerde tek soru yöntemin mertebesi değildir; yöntemin, denklemin koruduğu nicelikleri koruyup korumadığı da önemlidir.

## Osilatörün enerjisi

$y_1' = y_2$, $y_2' = -y_1$ harmonik osilatörünü ve $E = \frac{1}{2} (y_1^{2} + y_2^{2})$ enerjisini alın. Çözümleri çemberlerdir ve $E$ sabittir. $y = y_1 + i y_2$ karmaşık sayısını yazın; böylece denklem $y' = -i y$ olur. Bu bölümdeki her yöntem, $y' = \lambda y$ test denkleminin $R$ fonksiyonuyla $y_{n + 1} = R(-ih) \, y_n$ biçimine indirgenir ve enerji her adımda $\lvert R(-ih) \rvert^{2}$ çarpanıyla değişir.

- *Euler yöntemi:* $R(z) = 1 + z$ ve $\lvert 1 - ih \rvert^{2} = 1 + h^{2}$. Enerji her adımda $1 + h^{2}$ çarpanıyla büyür.
- *Klasik Runge-Kutta yöntemi:* $R(z) = 1 + z + \frac{1}{2} z^{2} + \frac{1}{6} z^{3} + \frac{1}{24} z^{4}$. Kısa bir hesap $\lvert R(-ih) \rvert^{2} = 1 - \frac{1}{72} h^{6} + \frac{1}{576} h^{8}$ verir; enerji yavaşça azalır.
- *Yamuk yöntemi:* $R(z) = (1 + \frac{1}{2} z) / (1 - \frac{1}{2} z)$ ve $\lvert R(-ih) \rvert = 1$, çünkü pay ile payda karmaşık eşleniklerdir. Enerji tam olarak sabit kalır (@exr:osm-trapezoid-energy).

@fig:osm-energy içindeki resim, periyot başına 100 adımla ($h = 2\pi/100$) 1000 periyot boyunca bağıl enerji hatasını gösterir. Euler yönteminde enerji ilk periyotta $\%48$ artar ve on periyotta 50 katına çıkar, çünkü $(1 + h^{2})^{1000} = e^{3.94}$'tür. RK4 hatası periyot başına $8.5 \cdot 10^{-8}$ artar, yani zamanla orantılı büyür ve 1000 periyottan sonra $8.5 \cdot 10^{-5}$ olur. Yamuk yönteminin hatası yuvarlama düzeyinde kalır. Dördüncü yöntem olan simplektik Euler yönteminin $\%3$ gibi büyük bir hatası vardır, ama bu hata hiç büyümez.

::: figure fig:osm-energy {fig=c1-osm-energy width=0.8}
Harmonik osilatör için her periyottaki en büyük bağıl enerji hatası $\lvert E_n / E_0 - 1 \rvert$; periyot başına 100 adım, 1000 periyot, logaritmik ölçekler. Euler yöntemi 10 periyottan sonra grafikten çıkar ve klasik Runge-Kutta yönteminin hatası zamanla orantılı büyür. Simplektik Euler yöntemi $0.03$ civarında, yamuk yöntemi yuvarlama düzeyinde kalır.
:::

RK4 ile yamuk yöntemi arasındaki fark mertebeden değil, yapıdan kaynaklanır: yamuk yönteminin mertebesi 2'dir ve enerjiyi tam olarak korur.

## Simplektik Euler yöntemi

Bir mekanik sistemi, $q$ konumu ve $p$ momentumuyla $q' = p$, $p' = F(q)$ olarak yazın; osilatör için $F(q) = -q$ olur. Bu durumda [simplektik Euler yöntemi]{.idx} iki parçayı birbiri ardına, her birini en yeni değerlerle günceller:
$$ p_{n + 1} = p_n + h F(q_n) , \qquad q_{n + 1} = q_n + h p_{n + 1} . $$ {#eq:osm-symplectic-euler}
Yöntem açıktır, adım başına $F$'nin bir kez değerlendirilmesini gerektirir ve Euler yöntemi gibi mertebesi 1'dir.

```go file=examples/C1/ode/ode.go region=symplectic-euler
p1 := axpy(p, h, force(q)) // p_{n+1} = p_n + h F(q_n)
q1 := axpy(q, h, p1)       // q_{n+1} = q_n + h p_{n+1}
return q1, p1
```

Osilatör için yakın bir enerjiyi tam olarak korur. $\tilde E = \frac{1}{2} (p^{2} + q^{2} - h p q)$ olsun. $p_n = p_{n + 1} + h q_n$ ve $q_{n + 1} = q_n + h p_{n + 1}$ eşitliklerinden şu bulunur:
$$ p_n^{2} + q_n^{2} - h p_n q_n = p_{n + 1}^{2} + h p_{n + 1} q_n + q_n^{2} = p_{n + 1}^{2} + q_{n + 1}^{2} - h p_{n + 1} q_{n + 1} , $$
burada son adımda $q_{n + 1} (q_{n + 1} - h p_{n + 1}) = q_{n + 1} q_n = q_n^{2} + h p_{n + 1} q_n$ eşitliği kullanılır. Böylece $\tilde E$, hesaplanan noktalar boyunca sabittir. $\lvert pq \rvert \le E$ olduğundan gerçek enerji $\lvert E_n - \tilde E \rvert \le \frac{1}{2} h E_n$ eşitsizliğini sağlar. Burada $p_0 = 0$ olduğu için $E_0 = \tilde E$'dir, dolayısıyla $E_n (1 - \frac{1}{2} h) \le E_0$ olur ve bağıl enerji hatası, @fig:osm-energy içindeki resimde görüldüğü gibi, her zaman için $h / (2 - h) = 0.032$ değerinin altında kalır. Hesaplanan noktalar çembere yakın bir elips üzerindedir ve ondan hiç ayrılmaz.

Bu durum osilatöre özgü değildir. Her adım faz düzleminde alanları, daha genel olarak bir Hamilton sisteminin simplektik formunu koruyorsa, yönteme [simplektik]{.idx} denir. Adımı sabit olan bu tür yöntemler için geriye doğru hata analizi teorisi, hesaplanan noktaların değiştirilmiş bir Hamilton sisteminin kesin çözümüne yakın olduğunu gösterir. Bu durumda enerji hatası, $1/h$ ile üstel olarak büyüyen sürelerde $h^{p}$ büyüklüğünde kalır [@hairer2006]. Bu tür yapıları koruyan yöntemlerin incelenmesine [geometrik integrasyon]{.idx} denir. Simplektik Euler yöntemi, mertebesi 2 olan Störmer-Verlet yöntemi ve bazı kapalı Runge-Kutta yöntemleri simplektiktir; RK4 gibi açık Runge-Kutta yöntemleri değildir.

::: pitfall pit:osm-adaptive-structure
@sec:osm-step-control kısmındaki gibi bir adım uzunluğu kontrolü, simplektik bir yöntemin uzun süreli davranışını bozar: adımlar çözüme göre değişirse enerji hatası yeniden sürüklenir. Mekanik sistemlerin uzun simülasyonları için programlar, adımı sabit simplektik bir yöntem ya da özel değişken adımlı teknikler kullanır [@hairer2006].
:::

::: check chk:osm-long-time
1. $h = 0.01$ ile Euler yöntemi, osilatörün enerjisini 1000 adımda hangi çarpanla değiştirir?
2. Kapalı Euler yöntemi için $\lvert R(-ih) \rvert$ değerini hesaplayın. Enerjisi artar mı, azalır mı?
3. Simplektik Euler yönteminin osilatöre uygulanışında, $(q_0, p_0) = (1, 0)$ ile başlayarak, genel olarak $p_{n + 1}^{2} + q_{n + 1}^{2} \ne p_n^{2} + q_n^{2}$ olduğunu gösterin.
:::
