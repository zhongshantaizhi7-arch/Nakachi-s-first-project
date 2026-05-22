import random

cards = [-8,2,4,5,10,13,23,36,45,91]
tehuda = random.choice(cards)

def check(n,x):
    if n == 1:
        print("現在の値は、{}です。".format(x))
    else:
        print("このモードでは、checkを使えないよ！")

def math_yard(n,x):
    count = 0
    lose = 0
    while x != 73:
        print("\nどの操作を行いますか？(演算は、数字部分のみを打ってください)")
        judge = input("×３,＋５,-４,×７,＋８,÷２,check,give_up\n")
        #入力を受け取る
        
        if judge == "give_up":
            lose = 1
            break
        
        if judge == "check":
            check(n,x)
        
        elif judge == "3":
            x *= 3
            count += 1
            
        elif judge == "5":
            x += 5
            count += 1
            
        elif judge == "4":
            x -= 4
            count += 1
            
        elif judge == "7":
            x *= 7
            count += 1
            
        elif judge == "8":
            x += 8
            count += 1
            
        elif judge == "2":
            if x % 2 == 0:
                x /= 2
                count += 1
                
            else:
                print("数が奇数なので、そのまま返します")
                count += 1
        
        else:
            print("エラー")
    
    return count,lose


print("遊びたいゲームを選んでください。")
games = int(input("１：最短手を目指せ！　２：手札を当てろ！\n"))

if games == 1:
    print("手持ちの数が73になるように計算してください。")
    print("あなたの手札は、{}です。".format(tehuda))
    result,loser = math_yard(games,tehuda)
    if loser == 0:
        print("Congratulations!!")
        print("あなたの記録は、{}手でした。".format(result))
    else:
        print("Game Over")
    
if games == 2:
    x = random.randint(1,100)
    print("手持ちの数が73になるように計算してください。")
    print("ただし、あなたの手札は1〜100のうちのどれかです。")
    result,loser = math_yard(games,x)
    if loser == 0:
        print("Congratulations!!")
        print("あなたの記録は、{}手でした。".format(result))
        print("ちなみに、あなたの手札はなんでしょうか？")
        first_huda = int(input("1〜100のうちから選んでください"))
        if first_huda == x:
            print("どうして分かったのですか？！")
        else:
            print("違います。")
    else:
        print("Game Over")
    print("答えは、{}です。".format(x))
        
    
