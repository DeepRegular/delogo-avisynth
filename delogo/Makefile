# Makefile for VC


all: delogo.dll


delogo.dll: delogo.obj kernel.obj delogo.res
	link /DLL /OUT:delogo.dll delogo.obj kernel.obj delogo.res

.cpp.obj:
	cl /c /O2 /EHsc /Fo$@ $<

.rc.res:
	rc $<

delogo.obj: avisynth.h ../logo.h delogo.h kernel.h yuy2.h yv12.h
kernel.obj: kernel.h


clean:
	del *.obj *.res *.lib *.exp


