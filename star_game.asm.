org 100h
jmp start

px    db 40            ; مكان اللاعب
ex    db 20            ; عمود النجمة
ey    db 2             ; صف النجمة
score db 0
lives db 5
seed  db 7
txt1  db 'Score: $'
txt2  db 'Lives: $'
over  db 'GAME OVER   Score: $'

start:
    mov ax, 0B800h     ; ذاكرة الشاشة
    mov es, ax
    cld
    call clear_screen

game_loop:
    call erase_star    ; امسح النجمة
    call read_key      ; اقرأ الزرار
    call move_star     ; نزّل النجمة
    call draw_all      ; ارسم
    call wait_a_bit    ; استنى
    cmp lives, 0
    jne game_loop

    call game_over
    mov ah, 0          ; استنى زرار قبل الخروج
    int 16h
    mov ah, 4Ch
    int 21h

; DH=صف ، DL=عمود ، AL=الحرف ، AH=اللون
put_char:
    push ax
    push dx
    mov al, 80
    mul dh
    xor dh, dh
    add ax, dx
    shl ax, 1
    mov di, ax
    pop dx
    pop ax
    mov es:[di], ax
    ret

clear_screen:
    mov di, 0
    mov cx, 2000
    mov ax, 0720h
    rep stosw
    ret

; SI=النص ، DH=صف ، DL=عمود ، AH=اللون
print_text:
    lodsb
    cmp al, '$'
    je pt_done
    call put_char
    inc dl
    jmp print_text
pt_done:
    ret

; AL=الرقم ، DH=صف ، DL=عمود
num_at:
    xor ah, ah
    mov bl, 10
    div bl
    mov cl, ah
    add al, '0'
    mov ah, 0Fh
    call put_char
    inc dl
    mov al, cl
    add al, '0'
    mov ah, 0Fh
    call put_char
    ret

erase_star:
    mov dh, ey
    mov dl, ex
    mov ax, 0720h
    call put_char
    ret

read_key:
    mov ah, 1          ; في زرار؟
    int 16h
    jz rk_exit
    mov ah, 0
    int 16h
    cmp ah, 4Bh        ; سهم شمال
    je rk_left
    cmp ah, 1Eh        ; زرار A
    je rk_left
    cmp ah, 4Dh        ; سهم يمين
    je rk_right
    cmp ah, 20h        ; زرار D
    je rk_right
    cmp ah, 10h        ; زرار Q
    je rk_quit
    jmp rk_flush
rk_left:
    cmp px, 4
    jbe rk_flush
    sub px, 2
    jmp rk_flush
rk_right:
    cmp px, 75
    jae rk_flush
    add px, 2
    jmp rk_flush
rk_quit:
    mov lives, 0
rk_flush:
    mov ax, 0C00h      ; امسح الأزرار المتراكمة
    int 21h
rk_exit:
    ret

move_star:
    inc ey
    cmp ey, 20
    jne ms_done
    mov al, ex         ; وصلت الأرض: مسكتيها؟
    sub al, px
    add al, 2
    cmp al, 4
    jbe ms_caught
    dec lives
    jmp ms_new
ms_caught:
    inc score
ms_new:
    mov ey, 2
    call random_col
ms_done:
    ret

random_col:
    mov al, seed
    mov bl, 5
    mul bl
    add al, 3
    mov seed, al
    xor ah, ah
    mov bl, 70
    div bl
    add ah, 5
    mov ex, ah
    ret

draw_all:
    mov di, 3200       ; امسح صف اللاعب (صف 20)
    mov cx, 80
    mov ax, 0720h
    rep stosw

    mov al, px         ; ارسم اللاعب: 5 خانات خضراء
    xor ah, ah
    sub ax, 2
    shl ax, 1
    add ax, 3200
    mov di, ax
    mov cx, 5
    mov ax, 0A23h
    rep stosw

    mov dh, ey         ; ارسم النجمة
    mov dl, ex
    mov ax, 0E2Ah
    call put_char

    mov dh, 0          ; السكور
    mov dl, 0
    mov si, offset txt1
    mov ah, 0Fh
    call print_text
    mov al, score
    call num_at

    mov dh, 0          ; الأرواح
    mov dl, 12
    mov si, offset txt2
    mov ah, 0Fh
    call print_text
    mov al, lives
    call num_at
    ret

wait_a_bit:
    mov bx, 30         ; رقم أكبر = أبطأ
wb1:
    mov cx, 0FFFFh
wb2:
    loop wb2
    dec bx
    jnz wb1
    ret

game_over:
    call clear_screen
    mov dh, 10
    mov dl, 20
    mov si, offset over
    mov ah, 0Fh
    call print_text
    mov al, score
    call num_at
    ret
