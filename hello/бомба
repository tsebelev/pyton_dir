import time
import threading

def timer_func(seconds):
    """Функция обратного отсчета"""
    global bomb_active, current_seconds
    for i in range(seconds, 0, -1):
        if not bomb_active:
            return
        current_seconds = i
        time.sleep(1)
    if bomb_active:
        print("\n💥 БАБАХ! 💥")
        bomb_active = False

def main():
    global bomb_active, current_seconds
    bomb_active = True
    current_seconds = 40
    
    print("⚠️  БОМБА АКТИВИРОВАНА! ⚠️")
    print("-" * 40)
    
    # Запускаем таймер
    timer_thread = threading.Thread(target=timer_func, args=(40,))
    timer_thread.daemon = True
    timer_thread.start()
    
    correct_code = "7861230933"
    user_code = ""
    
    while bomb_active:
        # Выводим приглашение с текущим кодом
        print(f"\rОсталось {current_seconds} сек | Код: {user_code}", end="", flush=True)
        
        # Получаем ввод
        try:
            char = input()
            
            # Если ввели Enter и код полный
            if char == "" and len(user_code) == 10:
                if user_code == correct_code:
                    print("\n✅ БОМБА ОБЕЗВРЕЖЕНА! ✅")
                    bomb_active = False
                    break
                else:
                    print("\n❌ НЕВЕРНЫЙ КОД! ❌")
                    user_code = ""
                    continue
            
            # Добавляем цифры
            elif char.isdigit():
                user_code += char
                if len(user_code) > 10:
                    user_code = user_code[:10]
                    
        except:
            pass

if __name__ == "__main__":
    main()