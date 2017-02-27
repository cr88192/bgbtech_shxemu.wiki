SIMD Mode would replace the FPU instructions.

SZ: Selects 32 or 64-bit vector.
PR: Selects packed Byte or packed Word.

* F---
**	Fnm0 PADD FRm, FRn		//Packed Add
**	Fnm1 PSUB FRm, FRn		//Packed Sub
**	Fnm2 PMULL FRm, FRn		//Packed Mul (Low Bits)
**	Fnm3 PMULH FRm, FRn		//Packed Mul (High Bits)
**	Fnm4 ? FRm, FRn
**	Fnm5 ? FRm, FRn
**	Fnm6 FMOV.S @(R0,Rm), FRn
**	Fnm7 FMOV.S FRm, @(R0,Rn)
**	Fnm8 FMOV.S @Rm, FRn
**	Fnm9 FMOV.S @Rm+, FRn
**	FnmA FMOV.S FRm, @Rn
**	FnmB FMOV.S FRm, @-Rn
**	FnmC FMOV FRm, FRn
**	F--D
***		Fn0D FSTS FRn
***		Fm1D FLDS FRm
***		Fn2D ? FRn
***		Fm3D ? FRm
***		Fn4D PNEG FRn
***		Fn5D PABS FRn
***		Fn6D ? FRn
***		F-7D ?
***		Fn8D FLDR0 FRn		//MOV R0, FRn
***		Fn9D FSTR0 FRn		//MOV FRm, R0
***		FnAD PCNVBW FRn		//convert 4x packed bytes to 4x packed words (32->64)
***		FnBD PCNVWB FRm		//convert 4x packed words to 4x packed bytes (64->32)
***		F-CD -
***		F-DD -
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
**	FnmE FMAC FRm, FRn
