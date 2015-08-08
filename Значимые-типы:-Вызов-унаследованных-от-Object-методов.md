## Вызов через переменную типа `Point`
#### Переопределенный метод `ToString`
```csharp
p1.ToString();
```
```
IL_0041:  ldloca.s   p1
IL_0043:  constrained. Sample3.Point
IL_0049:  callvirt   instance string [mscorlib]System.Object::ToString()
IL_004e:  pop
```
```assembly
lea         ecx,[ebp-44h]             ;p1
call        0014C720                  
mov         dword ptr [ebp-7Ch],eax   ;результат
```
#### Непереопределенный метод `Equals`
```csharp
p1.Equals(p3);
```
```
IL_004f:  ldloca.s   p1
IL_0051:  ldloc.2    //p3
IL_0052:  box        Sample3.Point
IL_0057:  constrained. Sample3.Point
IL_005d:  callvirt   instance bool [mscorlib]System.Object::Equals(object)
IL_0062:  pop
```
```assembly
 mov         ecx,5E1A34h  
 call        00132100  
 mov         dword ptr [ebp-78h],eax  
 mov         ecx,5E1A34h  
 call        00132100  
 mov         dword ptr [ebp-80h],eax  
 mov         edi,dword ptr [ebp-80h]  
 add         edi,4  
 lea         esi,[ebp-44h]                ;p1
 movq        xmm0,mmword ptr [esi]  
 movq        mmword ptr [edi],xmm0  
 mov         eax,dword ptr [ebp-80h]  
 mov         dword ptr [ebp-0D0h],eax  
 mov         edi,dword ptr [ebp-78h]  
 add         edi,4  
 lea         esi,[ebp-54h]                ;p3
 movq        xmm0,mmword ptr [esi]  
 movq        mmword ptr [edi],xmm0  
 mov         eax,dword ptr [ebp-78h]  
 mov         dword ptr [ebp-0D4h],eax  
 mov         ecx,dword ptr [ebp-0D0h]  
 mov         edx,dword ptr [ebp-0D4h]  
 mov         eax,dword ptr [ecx]  
 mov         eax,dword ptr [eax+28h]      ;указатель на таблицу методов
 call        dword ptr [eax+4]            ;Equals
 mov         dword ptr [ebp-84h],eax      ;результат
```

## Вызов через упакованное в `object` значение типа `Point`
#### Переопределенный метод `ToString`
```csharp
boxed.ToString();
```
```
IL_00b1:  ldloc.3    //boxed
IL_00b2:  callvirt   instance string [mscorlib]System.Object::ToString()
IL_00b7:  pop
```
```assembly
 mov         ecx,dword ptr [ebp-58h]  ;boxed
 mov         eax,dword ptr [ecx]  
 mov         eax,dword ptr [eax+28h]  ;указатель на таблицу методов
 call        dword ptr [eax]          ;ToString
 mov         dword ptr [ebp-94h],eax  ;результат
```
#### Непереопределенный метод `Equals`
```csharp
boxed.Equals(p3);
```
```
IL_00b8:  ldloc.3    //boxed
IL_00b9:  ldloc.2    //p3
IL_00ba:  box        Sample3.Point
IL_00bf:  callvirt   instance bool [mscorlib]System.Object::Equals(object)
IL_00c4:  pop
```
```assembly
 mov         ecx,5E1A34h  
 call        00132100  
 mov         dword ptr [ebp-8Ch],eax  
 mov         eax,dword ptr [ebp-58h]         ;boxed
 mov         dword ptr [ebp-0E8h],eax  
 mov         edi,dword ptr [ebp-8Ch]  
 add         edi,4  
 lea         esi,[ebp-54h]                   ;p3
 movq        xmm0,mmword ptr [esi]  
 movq        mmword ptr [edi],xmm0  
 mov         eax,dword ptr [ebp-8Ch]  
 mov         dword ptr [ebp-0ECh],eax  
 mov         ecx,dword ptr [ebp-0E8h]  
 mov         edx,dword ptr [ebp-0ECh]  
 mov         eax,dword ptr [ecx]  
 mov         eax,dword ptr [eax+28h]         ;указатель на таблицу методов
 call        dword ptr [eax+4]               ;Equals
 mov         dword ptr [ebp-98h],eax         ;результат
```