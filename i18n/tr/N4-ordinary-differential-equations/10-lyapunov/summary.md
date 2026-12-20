---
title: Özet
source: content/N4-ordinary-differential-equations/10-lyapunov/summary.md
source_hash: "b2dbc825"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $\mathbf{p}$ denge noktası, yakınından başlayan çözümler tüm $t \ge 0$ için onun yakınında kalıyorsa kararlıdır (@def:lyap-stable). Kararlıysa ve yakındaki çözümler ona yakınsıyorsa asimptotik kararlıdır (@def:lyap-asymptotic). Aksi hâlde kararsızdır. Düzlemdeki bir doğrusal sistemde özdeğerler belirler (@ex:lyap-linear-cases). Kararlılık olmadan çekim mümkündür (@ex:lyap-attract).
- $V$ fonksiyonunun çözümler boyunca türevi $\dot V = \nabla V \cdot \mathbf{f}$ ile verilir (@eq:lyap-vdot) ve denklemi çözmeden hesaplanır. Lyapunov fonksiyonu $\mathbf{p}$ dışında pozitiftir ve $\dot V \le 0$ koşulunu sağlar (@def:lyap-function). Bu fonksiyon $\mathbf{p}$ noktasını kararlı yapar (@thm:lyap-stability). Sarkacın enerjisi ilk örnektir (@ex:lyap-pendulum).
- $\mathbf{p}$ dışında $\dot V < 0$ olan kesin Lyapunov fonksiyonu, $\mathbf{p}$ noktasını asimptotik kararlı yapar (@thm:lyap-asymptotic). $V$ fonksiyonunun kesin olduğu kompakt bir $V \le c$ alt düzey kümesi, çekim havzasının içinde yer alır (@def:lyap-basin, @prop:lyap-sublevel). @alg:lyap-basin bir havzayı bir ızgara üzerinde tahmin eder.
- Bir $A$ matrisinin her özdeğerinin gerçek kısmı ancak ve ancak pozitif tanımlı bir $Q$ için $A^{\mathsf T} P + PA = -Q$ Lyapunov denkleminin pozitif tanımlı bir çözümü varsa negatiftir (@thm:lyap-equation). Doğrusallaştırma için bulunan çözüm, bir denge noktasının yakınında kuadratik bir kesin Lyapunov fonksiyonu verir (@cor:lyap-linearization). @alg:lyap-solve denklemi bir doğrusal denklem sistemi olarak çözer.
- Sınırlı bir çözümün limit noktaları, boş olmayan kompakt bir değişmez küme oluşturur (@lem:lyap-limit-set). LaSalle değişmezlik ilkesi: $\dot V \le 0$ olan kompakt ve pozitif değişmez bir kümede çözümler, $\{ \dot V = 0 \}$ içindeki en büyük değişmez kümeye yakınsar (@thm:lyap-lasalle). $\{ \dot V = 0 \}$ içinde $\{ \mathbf{p} \}$ dışında hiçbir yörünge yoksa denge noktası asimptotik kararlıdır (@cor:lyap-lasalle-asymptotic). Sönümlü sarkaç buna örnektir (@ex:lyap-damped-pendulum).
- Bir gradyan sistemi olan $\mathbf{x}' = -\nabla V$ içinde $V$ fonksiyonu sabit olmayan her çözüm boyunca kesin olarak azalır, periyodik yörünge yoktur ve yalıtılmış bir kesin minimum asimptotik kararlıdır (@def:lyap-gradient-system, @prop:lyap-gradient). Bir Hamilton sistemi olan $\mathbf{x}' = J \nabla H$ içinde $H$ fonksiyonu çözümler boyunca sabittir ve $H$ fonksiyonunun kesin bir ekstremumu kararlıdır ama asimptotik kararlı değildir (@def:lyap-hamiltonian, @prop:lyap-hamiltonian).
- Chetaev teoremi, kararsızlığı şu özellikleri taşıyan bir fonksiyonla ispatlar: fonksiyon, $\mathbf{p}$ noktasına ulaşan bir $G$ bölgesinde pozitif ve artandır, sınırında ise $V = 0$ olur (@thm:lyap-chetaev). Ters sarkaç, $V = uv$ ile kararsızdır (@ex:lyap-inverted-pendulum).
- Lyapunov fonksiyonunu bulan genel bir yöntem yoktur. Enerjiler, Lyapunov denkleminden gelen kuadratik formlar ve hesaplanan havzalar farklı büyüklükte bölgeler verir. Hesaplanan bir havza bir tahmindir, ispat değildir.
