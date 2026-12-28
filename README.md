# Integrated Circuits

This repository contains my coursework for Integrated Circuits (ENCS3330) at Birzeit University. It includes our team project on hardware security and my coursework on CMOS latches and flip-flops.

## 4×4 SRAM PUF with unstable-bit detection

Our team designed a small SRAM-based physical unclonable function (PUF) in Electric VLSI using the MOSIS C5 process. We explored how manufacturing variations can be used to derive a device identity, and how repeated reads can help identify unreliable bits.

The design includes a 16-cell SRAM array, precharge circuitry, a row decoder, a column multiplexer, a Schmitt-trigger readout, two D flip-flops and an XOR-based unstable-bit detector. The detector flags a selected cell when the two captured readings disagree.

We created transistor-level schematics and physical layouts, and documented our SPICE simulations. The report presents measured simulation delays and power consumption; it does not claim fabricated silicon results or a complete authentication system.

- [Project design library](Project_Library.jelib)
- [Original project report](IC_Paper.pdf)
- [Original presentation](Presentation.pdf)

Team: Mohammad Shtayeh, Monther Alhaj, Mahdi Abu Hmod and Bakr Shalabi.

## Assignment 2 — CMOS latch and flip-flop

This assignment contains the Electric VLSI design libraries and SPICE decks for the latch and flip-flop, including schematic and layout versions.

| Circuit | Electric VLSI | Schematic SPICE | Layout SPICE |
| --- | --- | --- | --- |
| Latch | [Library](1232703_LATCH.jelib) | [Deck](1232703_LATCH.cir) | [Deck](1232703_LATCH_LAYOUT.cir) |
| Flip-flop | [Library](1232703_FLIPFLOP.jelib) | [Deck](1232703_FLIPFLOP.cir) | [Deck](1232703_FLIPFLOP_LAYOUT.cir) |

The assignment files include the [C5 model file](C5_models.txt). The original design libraries may contain local simulator/model paths that need adjustment on another machine.

## Tools

Electric VLSI, SPICE, CMOS and MOSIS C5.

These are the original coursework files, not a production security design. The report and slides retain the original team credits and student details; review those and the course model file before making the repository public.
