---
title: Modeller olarak denklemler
source: content/N4-ordinary-differential-equations/01-first-order/01-foe-models.md
source_hash: "30cb8dc1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir [[differential-equation]] bilinmeyen bir fonksiyonu türevleriyle ilişkilendirir. Denklemin [mertebe]{.idx}si, içindeki en yüksek türevin mertebesidir. Bu bölüm, normal biçimdeki birinci mertebeden denklemleri ele alır:
$$ y' = f(t, y) , $$ {#eq:foe-normal-form}
Burada $f$, düzlemin $U$ açık kümesinde sürekli bir fonksiyondur (@def:ode-first-order). Bir çözüm, $J$ aralığında türevlenebilir bir $y$ fonksiyonudur ve her $t \in J$ için $(t, y(t)) \in U$ ile $y'(t) = f(t, y(t))$ sağlanır. $t$ değişkeni çoğu zaman zamandır. Bir [[initial-value-problem]], $y(t_0) = y_0$ koşulunu ekler (@def:solution-ivp). N1'de Picard ve Lindelöf teoremi, $f$ fonksiyonu $y$ bakımından bir [[lipschitz-condition]] sağladığında $t_0$ yakınında tek bir çözüm verdi (@thm:picard-lindelof). Bölüm 3 bunu sistemlere genişletir ve çözümün var olduğu en uzun aralığı bulur.

Serbest bir $C$ sabiti içeren ve her $C$ değeri için bir çözüm veren bir formüle [genel çözüm]{.idx} denir. $C$'nin bir değeri için elde edilen çözüme [özel çözüm]{.idx} denir. N1'deki iki yöntem genel çözümler verir. Bir [[separable-equation]] olan $y' = g(t) h(y)$ denklemi $\int dy/h(y) = \int g(t) \, dt$ ile çözülür (@prop:ode-separable). Bir [[linear-differential-equation]] olan $y' + a(t) y = b(t)$ denklemi, $A' = a$ olmak üzere $e^{A(t)}$ [[integrating-factor]] ile çözülür (@thm:linear-first-order):
$$ y(t) = e^{-A(t)} \Big( C + \int e^{A(s)} b(s) \, ds \Big) . $$ {#eq:foe-linear-solution}
Bu kısım birinci mertebeden dört model kurar. İlk üçü doğrusal ya da değişkenlerine ayrılabilir olduğu için bu formüllerle çözülür.

## Soğuma

$T$ sıcaklığındaki bir fincan kahve, $A$ sıcaklığındaki bir odada duruyor. Newton'un soğuma yasası, sıcaklığın $T - A$ farkıyla orantılı bir hızla değiştiğini söyler:
$$ T' = -k (T - A) , \qquad k > 0 . $$ {#eq:foe-cooling}
Denklem hem doğrusal hem de değişkenlerine ayrılabilirdir. $u = T - A$ alınırsa $u' = -ku$ olur, dolayısıyla $u = u_0 e^{-kt}$ bulunur (@thm:exp-ode-unique) ve
$$ T(t) = A + (T_0 - A) e^{-kt} . $$
Her çözüm, @fig:foe-cooling içindeki gibi, oda sıcaklığına yukarıdan ya da aşağıdan yaklaşır. $A$ sabiti, tek sabit çözümdür.

::: example ex:foe-coffee (Bir fincan kahve)
Kahve $20^\circ$'lik bir odada $90^\circ$'dedir ve $5$ dakika sonra $70^\circ$'dir. O hâlde $50 = 70 e^{-5k}$ olur, dolayısıyla $k = \tfrac15 \ln 1.4 = 0.0673$ bulunur (dakika başına). Kahve, $20 = 70 e^{-kt}$ olduğunda, yani $t = \ln 3.5 / k = 18.6$ dakikada $40^\circ$'ye ulaşır. $k$ sabiti iki ölçümden geldi ve model bundan sonra bütün sonraki sıcaklıkları tahmin eder.
:::

::: figure fig:foe-cooling {fig=n4-foe-cooling width=0.8}
$A = 20$ ve $k = 0.0673$ için, $90$, $50$ ve $5$ başlangıç sıcaklıklarında Newton'un soğuma yasası @eq:foe-cooling. Kesikli çizgi olan $T = 20$ sabit çözümdür. Nokta, @ex:foe-coffee içindeki kahvenin $40^\circ$'ye ulaştığı zamanı gösterir.
:::

## Karışım

Bir tankta $100$ litre su ve içinde $x(t)$ kilogram tuz var. Her litresinde $0.2$ kilogram tuz bulunan tuzlu su dakikada $5$ litre hızla giriyor ve iyi karışmış sıvı aynı hızla çıkıyor. Tuz dakikada $5 \cdot 0.2 = 1$ kilogram hızla giriyor. Tuz $5 \cdot x/100$ hızıyla çıkıyor, çünkü tankın her litresinde $x/100$ kilogram tuz vardır. Böylece
$$ x' = 1 - \frac{x}{20} . $$
Bu, $k = 1/20$ ve $A = 20$ olan bir soğuma yasasıdır. $x(0) = 0$ koşuluyla çözüm $x(t) = 20 (1 - e^{-t/20})$ olur. Tuz miktarı, giren sıvının derişimindeki miktar olan $20$ kilograma yaklaşır ve bunun yarısına $t = 20 \ln 2 = 13.9$ dakikada ulaşır. Çıkış girişten yavaşsa, örneğin dakikada $4$ litre, $V(t) = 100 + t$ hacmi büyür ve denklemde $1/20$ yerine $4/V(t)$ katsayısı bulunur. O zaman denklem, değişken katsayılı doğrusal bir denklemdir ve @eq:foe-linear-solution onu yine çözer (@exr:foe-classify).

## Direnç altında düşme

$m$ kütleli bir cisim havada düşüyor. Yerçekimi onu $mg$ kuvvetiyle aşağı çeker ve yüksek hızda hava $cv^2$ kuvvetiyle geri iter. Burada $v$ aşağı yöndeki hızdır. Newton'un ikinci yasası şunu verir:
$$ m v' = mg - c v^2 , \qquad\text{ya da}\qquad v' = g \Big( 1 - \frac{v^2}{v_T^2} \Big), \quad v_T = \sqrt{mg/c} . $$ {#eq:foe-drag}
Denklem değişkenlerine ayrılabilirdir, doğrusal değildir. $0 \le v < v_T$ için basit kesirler şunu verir:
$$ \int \frac{dv}{1 - v^2/v_T^2} = \frac{v_T}{2} \ln \frac{v_T + v}{v_T - v} = g t + C . $$
$v(0) = 0$ koşulundan $C = 0$ bulunur ve $v$ için çözülürse
$$ v(t) = v_T \tanh \frac{g t}{v_T} . $$
Kontrol doğrudandır: $v' = g \, (1 - \tanh^2(gt/v_T)) = g (1 - v^2/v_T^2)$. Hız, $v_T$ [limit hız]{.idx}ına doğru artar ve ona hiçbir zaman ulaşmaz. $v_T$ sabiti yine bir sabit çözümdür. Bu türden bir sabit çözüm bir dengedir ve @sec:foe-phase-line dengeleri genel olarak inceler.

## Bir popülasyonun büyümesi

Doğumları ve ölümleri büyüklüğüyle orantılı olan $y$ büyüklüğündeki bir popülasyon $y' = ry$ ile büyür. Besin sınırlıysa popülasyon büyüdükçe hız düşer ve en basit model [[logistic-equation]] olur:
$$ y' = r y \Big( 1 - \frac{y}{K} \Big) , $$ {#eq:foe-logistic}
Burada $r > 0$ büyüme hızı ve $K > 0$ kapasitedir (@eq:ode-logistic). N1 bunu değişkenlere ayırma ile çözdü: $y(0) = y_0 > 0$ olan çözüm $y(t) = K / \big(1 + (K/y_0 - 1) e^{-rt}\big)$ biçimindedir (@eq:ode-logistic-solution). @sec:foe-substitutions bunu ikinci kez bir Bernoulli denklemi olarak çözer ve @sec:foe-phase-line davranışını formül olmadan okur.

## Formüllerin gizledikleri

Bir genel çözüm bazı çözümleri kaçırabilir. $y' = y^2$ için değişkenlere ayırma $y = 1/(C - t)$ verir ve hiçbir $C$ değeri $y = 0$ çözümünü vermez. Bir genel çözüm, var olduğu aralığı da gizleyebilir. $1/(C - t)$, $(-\infty, C)$ üzerinde bir çözümdür ve başka bir çözüm olarak $(C, \infty)$ üzerinde de çözümdür. Bir çözüm her zaman tek bir aralık üzerinde bir fonksiyondur ve Bölüm 3 bunu maksimal çözümle kesinleştirir.

::: pitfall pit:foe-general-solution (Bir formül, bütün çözümlerin kümesi değildir)
Tek sabitli bir genel çözüm bütün çözümleri içermek zorunda değildir. Her $t$ için $f(t, c) = 0$ olan $y = c$ sabit çözümlerini ayrıca kontrol edin ve her çözümü aralığıyla birlikte verin. Bir Lipschitz koşulu altında her çözüm tek bir değerle belirlenir (@thm:picard-lindelof). Dolayısıyla sabit bir $t_0$ için her $y(t_0)$ başlangıç değerini tek bir kez alan bir formül, $t_0$ yakınındaki bütün çözümleri gerçekten verir.
:::

Dört modelin biçimi ortaktır. Değişim hızı bir kazanç ile bir kaybın toplamıdır ve her biri o anki duruma bağlıdır. Yalnızca düşen cisim ve popülasyon doğrusal olmayan bir $f$ ister. İlgi çeken modellerin çoğu doğrusal değildir ve bölümün geri kalanı onlar için yöntemleri verir.

::: check chk:foe-models
1. Dört modelden hangileri doğrusaldır, hangileri değişkenlerine ayrılabilirdir?
2. Düşen cisim modelinde, cisim $v(0) = 2 v_T$ hızıyla başlıyorsa $v(t)$ fonksiyonunu bulun. Hız $v_T$ değerine ulaşır mı?
3. $10^\circ$'deki su, $200^\circ$'lik bir fırına konuyor ve $4$ dakika sonra $50^\circ$'dedir. Soğuma yasasını kullanarak $8$ dakika sonraki sıcaklığını bulun.
:::
