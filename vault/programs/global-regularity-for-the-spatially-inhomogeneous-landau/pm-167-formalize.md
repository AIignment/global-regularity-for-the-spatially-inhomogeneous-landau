---
id: "pm-167-formalize"
type: step
program: "global-regularity-for-the-spatially-inhomogeneous-landau"
title: "Formalize Inhomogeneous Landau–Coulomb Global Regularity (HST All-Moment Data) in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/global-regularity-for-the-spatially-inhomogeneous-landau/#step-pm-167-formalize"
tags:
  - agihome/step
  - agihome/program/global-regularity-for-the-spatially-inhomogeneous-landau
  - agihome/status/verified
---

# Formalize Inhomogeneous Landau–Coulomb Global Regularity (HST All-Moment Data) in Lean 4

Program: [[programs/global-regularity-for-the-spatially-inhomogeneous-landau/index|Inhomogeneous Landau–Coulomb Global Regularity (HST All-Moment Data)]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Inhomogeneous Landau–Coulomb Global Regularity (HST All-Moment Data): Fix a positive physical constant a. On [0,infinity) times R^3_x times R^3_v consider the classical Landau equation (partial_t+v dot grad_x)f=Q(f,f), where Q(f,f)=div_v integral_{R^3} A(v-w)[f(t,x,w) grad_v f(t,x,v)-f(t,x,v) grad_w f(t,x,w)]dw and A(z)=a |z|^(-1)(I-z tensor z/|z|^2) for z!=0. For every nonnegative initial datum f_0 on R^6 with f_0 in the global Holder space C^alpha for some 0<alpha<1, sup_{x,v}<v>^k f_0(x,v)<infinity for every k>=0, and constants delta,r_0,R>0 such that for every x there exists |v_x|<R with f_0>=delta on the Euclidean R^6 ball B_{r_0}(x,v_x), does the classical solution branch constructed in HST Theorems 1.2–1.4 have maximal continuation time T_E=infinity? Here <v>=(1+|v|^2)^(1/2); the branch matches f_0 as t decreases to zero, is smooth for positive time, and has all polynomial velocity weights bounded on every finite time slab of its existence. The exact question is global extension of that branch, with the sufficiently decaying uniformly continuous kinetic weak uniqueness convention in HST Section 5, not uniqueness among all generalized weak solutions. The HST Coulomb continuation quantity is Psi(T)=esssup_{0<=t<=T,x} integral f(t,x,v)dv + esssup_{0<=t<=T,x,v} f(t,x,v). Finite Psi on every finite time slab is the associated continuation criterion, not an extra hypothesis presumed true. No smallness near equilibrium, finite total spatial mass or uniform bound across different initial data is imposed.

## Dependencies

### Unlocks

- [[programs/global-regularity-for-the-spatially-inhomogeneous-landau/pm-167-frontier|Map barriers, subcases & attack frontier for Inhomogeneous Landau–Coulomb Global Regularity (HST All-Moment Data)]]

<!-- agihome:end -->

## Notes
