---
title: Özet
source: content/C4-optimization/03-optimality-kkt/summary.md
source_hash: "c8d1365b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir problem, $g_i(x) \le 0$ ve $h_j(x) = 0$ ile belirlenen olurlu küme üzerinde bir amaç fonksiyonunu minimize eder. Olurlu küme kompaktsa ya da amaç fonksiyonu koersifse bir minimum noktası vardır. Bir dışbükey programda her yerel minimum noktası globaldir (@def:kkt-problem, @prop:kkt-existence, @def:kkt-convex-problem, @prop:kkt-local-global).
- Kısıt yoksa bir minimum noktasında $\nabla f = 0$'dır ve Hesse matrisi pozitif yarı tanımlıdır; $\nabla f = 0$ ve pozitif tanımlı bir Hesse matrisi ise bir kesin yerel minimum noktası verir (@prop:kkt-second-order-unconstrained).
- Bir küme üzerindeki bir yerel minimum noktasında hiçbir teğet doğrultu yokuş aşağı inmez. Dışbükey bir kümede bu, $-\nabla f(x^*) \in N_C(x^*)$ ya da $x^* = P_C(x^* - t \nabla f(x^*))$ biçiminde yazılır ve dışbükey $f$ için yeter koşuldur (@def:kkt-tangent-cone, @def:kkt-normal-cone, @prop:kkt-normal-cone-examples, @thm:kkt-variational, @prop:kkt-fixed-point).
- LICQ altında, ya da daha genel olarak MFCQ altında, bir yerel minimum noktası bir KKT noktasıdır: Lagrange fonksiyonunun durağanlığı, olurluluk, $\lambda \ge 0$ ve tamamlayıcı gevşeklik. Bir kısıt nitelemesi yoksa yalnızca Fritz John koşulları geçerlidir ve bir sivri noktada çarpanlar var olmayabilir (@def:kkt-active, @prop:kkt-tangent-linearized, @def:kkt-licq, @def:kkt-mfcq, @thm:kkt-licq, @def:kkt-point, @thm:kkt-fritz-john, @prop:kkt-mfcq).
- Lagrange fonksiyonunun kritik koni üzerindeki Hesse matrisi, bir KKT noktasının türünü belirler (@def:kkt-critical-cone, @thm:kkt-second-order).
- Bir dışbükey programda her KKT noktası bir minimum noktasıdır. Slater koşulu altında her minimum noktası bir KKT noktasıdır ve aynı çarpanlar bütün minimum noktaları için geçerlidir (@thm:kkt-sufficient, @def:kkt-slater, @thm:kkt-convex-slater, @prop:kkt-multipliers-independent).
- Bu koşullar Markowitz'in portföy problemini çözer ve su doldurmayı verir. Küçük ikinci dereceden problemler bütün aktif kümeleri deneyerek çözülebilir (@prop:kkt-markowitz, @prop:kkt-water-filling, @alg:kkt-active-set-qp, @alg:kkt-check, @alg:kkt-water-filling).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $p^*$ | bir problemin optimal değeri, amaç fonksiyonunun olurlu küme üzerindeki infimumu | @sec:kkt-problems |
| $T_C(x)$ | bir $C$ kümesinin bir $x$ noktasındaki teğet konisi | @sec:kkt-convex-set |
| $N_C(x)$ | bir dışbükey $C$ kümesinin bir $x$ noktasındaki normal konisi | @sec:kkt-convex-set |
| $\mathcal{A}(x)$ | bir olurlu $x$ noktasının aktif kümesi, yani $g_i(x) = 0$ olan $i$ indisleri | @sec:kkt-theorem |
| $\mathcal{L}(x, \lambda, \nu)$ | kısıtlı bir problemin Lagrange fonksiyonu, $\mathcal{L}(x, \lambda, \nu) = f(x) + \sum_i \lambda_i g_i(x) + \sum_j \nu_j h_j(x)$ | @sec:kkt-theorem |
| $\mathcal{C}(x^*, \lambda^*)$ | $\lambda^*$ çarpanlarıyla bir $x^*$ KKT noktasının kritik konisi | @sec:kkt-second-order |
