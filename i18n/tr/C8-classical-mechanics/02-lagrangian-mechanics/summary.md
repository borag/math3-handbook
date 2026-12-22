---
title: "Özet"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/summary.md
source_hash: "49125b18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Holonom bir kısıt, bir regüler değerdeki $\mathbf{g}(\mathbf{x}) = \mathbf{c}$ denklemidir. Konumlar bir $Q$ manifoldu oluşturur ve genelleştirilmiş koordinatlar onun haritalarıdır (@def:lagm-configuration-space, @def:lagm-generalized-coordinates).
- İdeal bir kısıt sanal yer değiştirmeler üzerinde iş yapmaz. Bu, ancak ve ancak $m\mathbf{x}'' - \mathbf{F}$, $Q$'ya normal ise geçerlidir (@thm:lagm-dalembert). Kuvveti çarpanlar verir (@prop:lagm-constraint-force).
- $L = T - U$ ile ilke, her koordinat için bir tane olmak üzere @eq:lagm-lagrange Lagrange denklemleri olur (@prop:lagm-lagrange-equations).
- Bir Lagranjiyen, $TQ$ üzerinde bir fonksiyondur. Denklemler her haritada aynı biçimdedir (@thm:lagm-coordinate-free). $W$ tersinirse $TQ$ üzerinde bir vektör alanıdırlar (@prop:lagm-second-order-field).
- $L$, $t$'ye bağlı olmadığında enerji fonksiyonu sabittir (@thm:lagm-energy). Bir doğal sistem için $T + U$'dur.
- Dönen bir çerçeve, Coriolis kuvvetini ve merkezkaç kuvvetini ekler (@prop:lagm-rotating-frame). Halkadaki boncuk $\Omega^2 > g/R$ olduğunda en alttan ayrılır (@prop:lagm-hoop).
- Bir $e\,\mathbf{A} \cdot \mathbf{v}$ terimi manyetik kuvveti verir (@prop:lagm-lorentz). Bir $df/dt$ terimi kuvvet vermez (@prop:lagm-gauge).
- Enerji ve artık, hesaplanan bir hareketi test eder (@alg:lagm-double-pendulum, @alg:lagm-residual). Çift sarkacın hassas bağımlılığını ortadan kaldırmazlar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $Q$, $q = (q^i)$ | konfigürasyon uzayı ve koordinatları | @sec:lagm-opening |
| $\mathbf{X}$ | koordinatların fonksiyonu olarak konum | @sec:lagm-opening |
| $\mathbf{F}$, $\mathbf{R}$ | bilinen kuvvet ve kısıt kuvveti | @sec:lagm-dalembert |
| $T$, $U(q)$, $L$ | kinetik enerji, potansiyel enerji ve Lagranjiyen | @sec:lagm-equations |
| $W$, $Z$ | $v$'ye göre ikinci türevlerin matrisi ve $TQ$ üzerindeki alan | @sec:lagm-tq |
| $E$ | enerji fonksiyonu | @sec:lagm-energy |
| $\Omega$, $\boldsymbol{\Omega}$ | bir dönmenin açısal hızı ve vektörü | @sec:lagm-rotating |
| $\mathbf{A}$, $\phi$, $e$ | vektör potansiyeli, elektrik potansiyeli ve yük | @sec:lagm-magnetic |
