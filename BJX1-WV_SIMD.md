Possible More-powerful SIMD for the BJX1 ISA.
* Will add 16x 128-bit vector registers (XR0..XR15).
** May be paired as 8x 256-bit vector registers (YR0..YR7).
* Packed Byte, Word, Long, Float, Double

VV (Arith):
* wwtttrrr
** ww=00: 32 (FRn)
** ww=01: 64 (DRn)
** ww=10: 128 (XRn)
** ww=11: 256 (YRn)
** tt=000: Pack Byte
** tt=001: Pack Word
** tt=010: Pack Long
** tt=011: Resv
** tt=100: Pack Half
** tt=101: Pack Float
** tt=110: Pack Double
** tt=111: Resv

VV (PMOV):
* wwrrwwrr

Instructions
* F---
**	8Evv-Fnm0 PADD FRm, FRn		//Packed Add (Modular)
**	8Evv-Fnm1 PSUB FRm, FRn		//Packed Sub (Modular)
**	8Evv-Fnm2 PMULL FRm, FRn		//Packed Mul (Low Bits)
**	8Evv-Fnm3 PMULH FRm, FRn		//Packed Mul (High Bits)
**	8Evv-Fnm4 PADDS FRm, FRn		//Packed Add (Signed Saturate)
**	8Evv-Fnm5 PADDU FRm, FRn		//Packed Add (Unsigned Saturate)
**	8Evv-Fnm6 PMOV.S @(R0,Rm), FRn
**	8Evv-Fnm7 PMOV.S FRm, @(R0,Rn)
**	8Evv-Fnm8 PMOV.S @Rm, FRn
**	8Evv-Fnm9 PMOV.S @Rm+, FRn
**	8Evv-FnmA PMOV.S FRm, @Rn
**	8Evv-FnmB PMOV.S FRm, @-Rn
**	8Evv-FnmC PMOV FRm, FRn
**	F--D
***		Fn0D FSTS FPUL, FRn
***		Fm1D FLDS FRm, FPUL
***		Fn2D ? FRn
***		Fm3D ? FRm
***		Fn4D PNEG FRn		//Negate packed values
***		Fn5D PABS FRn		//Absolute of packed values
***		Fn6D ? FRn
***		F-7D ?
***		Fn8D ? FSTR0 R0, FRn	//MOV R0, FRn
***		Fn9D ? FLDR0 FRn, R0	//MOV FRm, R0
***		FnAD PCNVBW FPUL, FRn	//convert 4x packed bytes to 4x packed words (32->64)
****		  FnAD PCNVHF FPUL, FRn	//Convert 2x Half to 2x Float
***		FnBD PCNVWB FRm, FPUL	//convert 4x packed words to 4x packed bytes (64->32)
****		  FnBD PCNVFH FRm, FPUL	//Convert 2x Float to 2x Half
***		F-CD -
***		FiDD PSETMD		//Packed Set Mode
***		F-ED / FIPR
***		F-FD
****			F0FD / FSCA			//Sin/Cos
****			F1FD / FTRV2
****			F2FD / FSCA			//
****			F3FD FSCHG			//Flips FPSCR.SZ
****			F4FD / FSCA			//
****			F5FD / FTRV2
****			F6FD / FSCA			//
****			F7FD / FPCHG		//Flips FPSCR.PR
****			F8FD / FSCA			//
****			F9FD / FTRV2
****			FAFD / FSCA			//
****			FBFD / FRCHG		//Flips FPSCR.FR
****			FCFD / FSCA			//
****			FDFD / FTRV2
****			FEFD / FSCA			//
**	FnmE ?
**      FooF ? (Escape 32 for FPU/SIMD Ops)
