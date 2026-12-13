#  gdb is free bro !!

## Challenge description
> do you know how to use gdb ?

**Author:** devobass, vtnam
## Solution
```C++
int __fastcall main(int argc, const char **argv, const char **envp)
{
  char v4[60]; // [rsp+0h] [rbp-40h] BYREF
  int v5; // [rsp+3Ch] [rbp-4h]

  v5 = 0;
  printf("Your flag is: ");
  __isoc99_scanf("%s", v4);
  while ( (unsigned int)compare((__int64)&FLAG_ARR, v4) )
  {
    puts("WRONG!");
    printf("Your flag is: ");
    __isoc99_scanf("%s", v4);
  }
  puts("Correct!");
  return 0;
}
```
```C++
__int64 __fastcall compare(__int64 a1, const char *a2)
{
  unsigned __int64 i; // [rsp+10h] [rbp-20h]

  if ( strlen(a2) == 0x33 )
  {
    for ( i = 0; i < 52; ++i )
    {
      if ( decrypt_at_offset(a1, i) != a2[i] )
        return 1;
    }
    return 0;
  }
  else
  {
    return 1;
  }
}
```
Vì hàm `decrypt_at_offset` quá dài để reverse nên ta dùng `gdb` để xem nó check từng byte một. 

<img width="947" height="527" alt="image" src="https://github.com/user-attachments/assets/bd58d042-207f-4fb3-aa41-358cbac99983" />

Ta thấy tại `compare+93`, hàm sẽ so sánh byte đã được decrypt với input mình nhập vào, nếu đúng sẽ nhảy vào `compare+106`. Vậy ta đặt breakpoint tại `compare+93`, sau đó nhập vào 51 ký tự để xem được byte decrypt.

<img width="1912" height="776" alt="image" src="https://github.com/user-attachments/assets/4a71881a-a3d9-4844-a20b-118e738e79e1" />

Ta thấy thanh `eax` chứa byte mình cần. Sau đó ta `set $rip = *compare+106` để chương trình skip đoạn so sánh. Ta lặp lại thao tác này 51 lần.
```Python
decrypt = "57 31 7b 67 64 62 5f 31 73 5f 66 72 33 33 5f 62 72 30 5f 6e 33 76 33 72 5f 72 33 6c 79 5f 30 6e 5f 70 73 33 75 64 30 63 30 64 33 5f 61 68 72 69 61 6c 7d"
print(bytes.fromhex(decrypt))
```
flag: `W1{gdb_1s_fr33_br0_n3v3r_r3ly_0n_ps3ud0c0d3_ahrial}`
