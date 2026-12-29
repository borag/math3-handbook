---
title: Evrişim teoremi ve yerel asimptotik minimaks
source: content/P7-mathematical-statistics/12-convolution-theorem/index.md
source_hash: "0c0f88ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Limitte, normal bir ortalamanın bir kestiricisi, bir noktada örneklem ortalamasından daha iyi, başka her noktada onun kadar iyi olabilir. Her sonlu $n$ için ise bu iyi noktanın yakınındaki bazı noktalarda çok daha kötüdür (@fig:cvlm-hodges). Bu bölümün iki teoremi bu noktaları da hesaba katar.

::: figure fig:cvlm-hodges {fig=p7-cvlm-hodges width=0.8}
Hodges kestiricisi için $n E_\theta (T_n - \theta)^2$ sayısının $\theta$'ya göre grafiği; $N(\theta, 1)$'den $n = 25$ (noktalı), $100$ (kesikli) ve $400$ (düz) değer. Örneklem ortalaması için bu sayı $1$'dir (gri doğru).
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kestiricinin düzenli olup olmadığına skorla karar vermek;
- düzenli bir kestiricinin limit dağılımını en iyi normal dağılıma ve bağımsız gürültüye ayırmak;
- dağılımları her çanak biçimli kayıp için Anderson lemmasıyla karşılaştırmak;
- bir noktanın yakınındaki en büyük riski bütün kestiriciler için alttan sınırlamak;
- etkin etki fonksiyonunu, bir rahatsız edici parametre varken de, bulmak;
- bir kestiricinin bir noktadaki kazanç için ne ödediğini söylemek.

## Ön koşullar

Bölüm 2 ve 3: @def:dcsn-risk, @thm:dcsn-james-stein, @eq:dcsn-james-stein-risk, @eq:dcsn-poisson, @def:unbi-regular, @lem:unbi-interchange, @eq:unbi-efficient-score, @prop:unbi-nuisance, @eq:unbi-gamma, @cor:unbi-local. Bölüm 5 ve 6: @def:mzes-classical, @cor:mzes-mle, @eq:mzes-mle-law, @thm:mzes-one-step, @eq:mzes-one-step, @exr:mzes-gamma-shape, @def:dlth-asymptotically-linear, @eq:dlth-correlation, @ex:dlth-correlation. Bölüm 10 ve 11: @def:cgla-dqm, @prop:cgla-dqm-sufficient, @thm:cgla-lan, @eq:cgla-delta, @eq:cgla-lan, @cor:cgla-linear, @thm:cgla-third-lemma, @thm:cgla-representation, @prop:cgla-uniform, @thm:brvm-bayes-estimators. P2: @prop:sdist-quantile-asymptotic. P3: @thm:wconv-prokhorov, @thm:wconv-portmanteau, @thm:wconv-mapping, @thm:wconv-slutsky, @prop:wconv-ui-means, @prop:chf-vector-uniqueness, @thm:chf-levy-continuity. N1: @cor:ps-uniqueness. N6: @thm:fub-tonelli.

Bu bölümde $h$ yerel parametre, $\ell$ hata için bir kayıp, $L$ ve $M$ ise dağılımlardır. $\varphi_0$ ve $\Phi$, $N(0, 1)$'in yoğunluğu ve dağılım fonksiyonu, $\varphi_L$ ise $L$'nin karakteristik fonksiyonudur. Simetrik matrisler için $A \ge B$, $A - B$'nin pozitif yarı tanımlı olduğu anlamına gelir.

Programlar `examples/P7/efficiency/` klasöründedir.
