---
title: "Cisim önemli olduğunda"
source: content/A8-representations-of-finite-groups/02-maschke/07-msk-fields.md
source_hash: "baf8aa15"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Maschke teoremi, karakteristiği $|G|$'yi bölmeyen her cisim üzerinde geçerlidir. Ama indirgenemez parçalar cisme bağlıdır ve $p \mid |G|$ iken $\mathbb{F}_p$ üzerinde teorem geçerli değildir.

$120^\circ$'lik $r$ dönmesi, $C_3$'ün $\mathbb{R}^2$ üzerinde bir temsilini verir. Karakteristik polinomu olan $x^2 + x + 1$'in gerçek kökü yoktur, dolayısıyla $r$'nin gerçek bir özvektör doğrusu yoktur ve $\mathbb{R}^2$, $\mathbb{R}$ üzerinde indirgenemezdir. $\mathbb{C}$ üzerinde $\omega$ ve $\omega^2$ kökleri, @fig:msk-real-complex içinde gösterildiği gibi, $(1, -i)$ ve $(1, i)$'nin gerdiği iki değişmez doğru verir. $x^2 + x + 1$ polinomu $\mathbb{Q}$ üzerinde de indirgenemezdir, dolayısıyla $\begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$ tam sayılı matrisi, $C_3$'ün $\mathbb{Q}$ üzerinde derecesi $2$ olan indirgenemez bir temsilini verir. Çin kalan teoremi gereğince $\mathbb{Q}[C_3] \cong \mathbb{Q}[x]/(x^3 - 1) \cong \mathbb{Q} \times \mathbb{Q}(\omega)$ olur ve bu düzlem $\mathbb{Q}(\omega)$ çarpanıdır.

::: figure fig:msk-real-complex {fig=a8-msk-real-complex width=0.95}
Solda: $120^\circ$'lik dönme $\mathbb{R}^2$'nin her doğrusunu yerinden oynatır. Sağda: $\mathbb{C}$ üzerinde bu dönmenin birim çember üzerinde $\omega$ ve $\omega^2$ özdeğerleri vardır; özvektörleri $(1, -i)$ ve $(1, i)$'dir.
:::

Şimdi üçgenin düzlemini, $S_3$'ün tam sayılı matrisleriyle, karakteristikleri farklı cisimler üzerinde alın. @fig:msk-fields yanıtları listeler.

- Karakteristik $0$: $k = \mathbb{Q}, \mathbb{R}, \mathbb{C}$ için $k[S_3] \cong k \times k \times M_2(k)$ olur (A6, @prop:artw-cs3) ve düzlem bunların her biri üzerinde indirgenemezdir.
- $\mathbb{F}_5$ ve $\mathbb{F}_7$: $p \nmid 6$, dolayısıyla $k[S_3]$ yarı basittir. Bütün doğruların taranması, düzlemin değişmez doğrusu olmadığını gösterir.
- $\mathbb{F}_2$: $2 \mid 6$, dolayısıyla @prop:msk-converse gereğince $\mathbb{F}_2[S_3]$ yarı basit değildir. $-1 = 1$ olduğundan işaret temsili aşikâr temsile eşittir. Düzlemin değişmez doğrusu yoktur.
- $\mathbb{F}_3$: $r$, $v_1 - v_2$ vektörünü sabit bırakır, çünkü $r(v_1 - v_2) = v_2 - v_3 = v_1 + 2v_2 = v_1 - v_2$. Her yansıma onu negatifine gönderir, dolayısıyla gerdiği doğru işaret temsilidir. Bu, tek değişmez doğrudur, dolayısıyla değişmez tümleyeni yoktur. $\mathbb{F}_3$ üzerinde bu düzlem $V_0$ değildir: $V_0$'daki değişmez doğru, $(1, 1, 1)$'in gerdiği doğrudur ve bu doğru aşikâr temsildir.

::: figure fig:msk-fields {fig=a8-msk-fields width=0.95}
Karakteristiği $p$ olan bir cisim üzerinde $S_3$'ün düzlemi. $p = 0, 5, 7$ için $k[S_3]$ cebiri yarı basittir ve düzlem indirgenemezdir. $p = 2$ için işaret temsili aşikâr temsile eşittir; $p = 3$ için düzlemin, tümleyeni olmayan değişmez bir doğrusu vardır.
:::

Geriye iki soru kalır. $\mathbb{R}$ üzerinde indirgenemez bir temsil için $\operatorname{End}_G$; $\mathbb{R}$, $\mathbb{C}$ ya da kuaterniyonlar olabilir; Bölüm 10 bunları karakterler üzerinde bir testle birbirinden ayırt eder. $p$, $|G|$'yi böldüğünde $\mathbb{F}_p$ üzerindeki temsiller ayrışmak zorunda değildir ve Bölüm 11 onlara ilk kez bakar.

::: check chk:msk-fields
1. $90^\circ$'lik dönme $\mathbb{R}$ üzerinde indirgenemez midir? $\mathbb{C}$ üzerinde?
2. $\mathbb{F}_3$ üzerinde $s_3$, düzlemin hangi vektörlerini sabit bırakır?
3. $\mathbb{F}_3$ üzerinde $S_3$'ün işaret temsili aşikâr temsilden farklı mıdır?
:::
