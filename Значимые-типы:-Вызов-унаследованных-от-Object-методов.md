```csharp
p1.ToString();
```
```assembly
lea         ecx,[ebp-44h]  
call        0014C790  
mov         dword ptr [ebp-74h],eax  
```

```csharp
p1.Equals(p3);
```
```assembly
mov         ecx,5C1C78h  
call        00132100  
mov         dword ptr [ebp-70h],eax  
mov         ecx,5C1C78h  
call        00132100  
mov         dword ptr [ebp-78h],eax  
mov         edi,dword ptr [ebp-78h]  
add         edi,4  
lea         esi,[ebp-44h]  
movq        xmm0,mmword ptr [esi]  
movq        mmword ptr [edi],xmm0  
mov         eax,dword ptr [ebp-78h]  
mov         dword ptr [ebp+FFFFFF54h],eax  
mov         edi,dword ptr [ebp-70h]  
add         edi,4  
lea         esi,[ebp-54h]  
movq        xmm0,mmword ptr [esi]  
movq        mmword ptr [edi],xmm0  
mov         eax,dword ptr [ebp-70h]  
mov         dword ptr [ebp+FFFFFF50h],eax  
mov         ecx,dword ptr [ebp+FFFFFF54h]  
mov         edx,dword ptr [ebp+FFFFFF50h]  
mov         eax,dword ptr [ecx]  
mov         eax,dword ptr [eax+28h]  
call        dword ptr [eax+4]  
mov         dword ptr [ebp-7Ch],eax  
```

```csharp
boxed.ToString();
```
```assembly
mov         ecx,dword ptr [ebp-58h]  
mov         eax,dword ptr [ecx]  
mov         eax,dword ptr [eax+28h]  
call        dword ptr [eax]  
mov         dword ptr [ebp+FFFFFF74h],eax  
```

```csharp
boxed.Equals(p3);
```
```assembly
mov         ecx,481C78h  
call        000B2100  
mov         dword ptr [ebp+FFFFFF7Ch],eax  
mov         eax,dword ptr [ebp-58h]  
mov         dword ptr [ebp+FFFFFF3Ch],eax  
mov         edi,dword ptr [ebp+FFFFFF7Ch]  
add         edi,4  
lea         esi,[ebp-54h]  
movq        xmm0,mmword ptr [esi]  
movq        mmword ptr [edi],xmm0  
mov         eax,dword ptr [ebp+FFFFFF7Ch]  
mov         dword ptr [ebp+FFFFFF38h],eax  
mov         ecx,dword ptr [ebp+FFFFFF3Ch]  
mov         edx,dword ptr [ebp+FFFFFF38h]  
mov         eax,dword ptr [ecx]  
mov         eax,dword ptr [eax+28h]  
call        dword ptr [eax+4]  
mov         dword ptr [ebp+FFFFFF70h],eax  
```