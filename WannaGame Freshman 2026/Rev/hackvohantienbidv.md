  hackvohantienBIDV

## Challenge description
> can you help me reverse this apk file ?

**Author:** vtnam
## Solution
<img width="1452" height="647" alt="image" src="https://github.com/user-attachments/assets/0f39b308-6155-4429-b8b2-7348c4e4909e" />

Chương trình yêu cầu 3 byte đầu là `W1{` và byte cuối là `}`. Sau đó nó chia làm 2 phần ở giữa, 1 phần `8 bytes`.

`Part1[i] ^ key[i % (len(key))] = enc[i]` => `Part1[i] = enc[i] ^ key[i % (len(key))]`
```Python
enc =  [87, 8, 48, 88, 10, 2, 67, 1]
key = b"droid"
Part1 = ""

for i in range(8):
    Part1 += chr(key[i%5] ^ enc[i])
print(Part1)
```
Ta được nửa flag đầu: `3z_1nf1n`
```Java
    private static boolean checkPart2(Context context, String str) {
        return Base64.encodeToString(new StringBuilder(str).reverse().toString().getBytes(), 2).equals(context.getString(R.string.secret));
    }
```
Ta thấy họ lấy `base64` của nửa flag sau, `reverse` lại để nó bằng biến `secret`. 
<img width="702" height="147" alt="image" src="https://github.com/user-attachments/assets/4adb836b-ee86-4f18-bdab-c8ff1a04cda3" />

Vậy ta muốn lấy được nửa flag sau thì ta `reverse` biến `secret` lại, sau đó decode `base64` là ra.
<img width="1525" height="488" alt="image" src="https://github.com/user-attachments/assets/de86d49f-7869-4048-8087-8c2efaed571f" />

nửa flag sau: `1t3_m0n3y`
flag: `W1{3z_1nf1n1t3_m0n3y}`

