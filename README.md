# EMVA-stratedgy-compared-to-a-passive-investment

import pandas as pd
import yfinance as y
import mathplotlib.pyplot as plt



ticker=input('please write a ticker')
start_date=dt.datetime(2020,9,9)
end_date=dt.datetime.now()

df=y.download(tickers=ticker,start=start_date,end=end_date,auto_adjust=False)

EMVA=[3,5,8,10,12,15,30,35,40,45,50,60]

for i in EMVA:
    df['EMVA'+str(i)]=df['Adj Close'].ewm(span=i).mean()

df['short_min'] = df[['EMVA3','EMVA5','EMVA8','EMVA10','EMVA12','EMVA15']].min(axis=1)
df['long_max'] = df[['EMVA30','EMVA35','EMVA40','EMVA45','EMVA50','EMVA60']].max(axis=1)
df=df.dropna()

#df.head()

Investment=float(input('how much do you want to invest'))
position= 0
Number_of_share= 0
cash=Investment

buy=[]
sell=[]


for i in df.index:
    short_min=min(df['EMVA3'][i],df['EMVA5'][i],df['EMVA8'][i],df['EMVA10'][i],df['EMVA12'][i],df['EMVA15'][i])
    long_max=max(df['EMVA30'][i],df['EMVA35'][i],df['EMVA40'][i],df['EMVA45'][i],df['EMVA50'][i],df['EMVA60'][i])

    price = df.loc[i, 'Adj Close']


    if short_min>long_max and position==0:
        Number_of_share=cash/price
        cash=0
        position=1
        #print('we buy at'+str(price))
        buy.append(price)
    elif long_max>short_min and position==1:
        cash=Number_of_share*price
        Number_of_share=0
        position=0
        #print('we sell at'+str(price))
        sell.append(price)

    
if position == 1:
    cash = Number_of_share * df['Adj Close'].iloc[-1]
    Number_of_share = 0
    position = 0
    sell.append(df['Adj Close'].iloc[-1])


final_value = cash
profit = final_value - Investment

percent_profit=(profit*100/Investment)

Passive_number_of_share= Investment/df['Adj Close'].iloc[1]
Passive_investment= (df['Adj Close'].iloc[-1]*Passive_number_of_share)-Investment

Percent_passive_investment=(Passive_investment*100)/Investment
print(f'the gains from the passive investment is {Passive_investment}')

print(f'the final value of the portfolio is {final_value}')
print(f'the profit is {profit}')
print(f"Trades executed: {len(buy)} buys / {len(sell)} sells")

diffrence_of_the_two_statedgy=percent_profit- Percent_passive_investment

print(f'With this stratedgy we gain {diffrence_of_the_two_statedgy}')



plt.figure(figsize=(12,6))
plt.plot(df.index, df['Adj Close'], label='Adj Close', color='black')
plt.plot(df.index, df['short_min'], label='Short-term Min EMA', color='green')
plt.plot(df.index, df['long_max'], label='Long-term Max EMA', color='red')

plt.title(f"{ticker} Price with Short-term Min & Long-term Max EMAs")
plt.xlabel("Date")
plt.ylabel("Price")
plt.legend()
plt.grid(True)
plt.show()

