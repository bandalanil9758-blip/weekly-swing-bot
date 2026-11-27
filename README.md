import yfinance as yf
import pandas as pd
import os, requests
from datetime import datetime

# --- 200 MIDCAP + SMALLCAP LIST ---
STOCKS = [
"COCHINSHIP.NS","MAZDOCK.NS","RVNL.NS","IRFC.NS","NBCC.NS","HUDCO.NS","IRCON.NS","BHEL.NS","BEL.NS",
"SUZLON.NS","YESBANK.NS","IDFCFIRSTB.NS","PNB.NS","CANBK.NS","UNIONBANK.NS","BANKBARODA.NS","FEDERALBNK.NS","IDFC.NS","RBLBANK.NS",
"TATAELXSI.NS","KPITTECH.NS","COFORGE.NS","PERSISTENT.NS","LTIM.NS","MPHASIS.NS","TATAELXSI.NS","CYIENT.NS","ZENSARTECH.NS",
"TATACHEM.NS","DEEPAKNTR.NS","AARTIIND.NS","NAVINFLUOR.NS","ATUL.NS","PIIND.NS","SRFL.NS","BALRAMCHIN.NS","FINEORG.NS",
"ASTRAL.NS","POLYCAB.NS","KEI.NS","KAYNES.NS","DIXON.NS","AMBER.NS","SYNGENE.NS","LAURUSLABS.NS","DIVISLAB.NS",
"ZYDUSLIFE.NS","IPCALAB.NS","ALKEM.NS","TORNTPHARM.NS","MANKIND.NS","METROPOLIS.NS","CROMPTON.NS","VOLTAS.NS",
"BLUESTARCO.NS","WHIRLPOOL.NS","TITAGARH.NS","JWL.NS","TEXRAIL.NS","KPIGREEN.NS","WAAREEENER.NS","GENSOL.NS",
"PRESTIGE.NS","BRIGADE.NS","OBEROIRLTY.NS","PHOENIXLTD.NS","GODREJPROP.NS","SOBHA.NS","LODHA.NS","DLF.NS",
"INDIAMART.NS","JUSTDIAL.NS","AFFLE.NS","TANLA.NS","ROUTE.NS","HAPPSTMNDS.NS","INTELLECT.NS","BSOFT.NS",
"EXIDEIND.NS","AMARAJABAT.NS","MOTHERSON.NS","SONACOMS.NS","ENDURANCE.NS","SFL.NS","MASTEK.NS","SONATSOFTW.NS",
"CHOLAHLDNG.NS","CUB.NS","KARURVYSYA.NS","CITYUNION.NS","DCBBANK.NS","J&KBANK.NS","EQUITASBNK.NS","UJJIVANSFB.NS",
"DELHIVERY.NS","NYKAA.NS","ZOMATO.NS","PAYTM.NS","PBFINTECH.NS","EASEMYTRIP.NS","IRCTC.NS","TATACOMM.NS",
"ASTRAZEN.NS","PFIZER.NS","GLAXO.NS","SANOFI.NS","ABBOTINDIA.NS","NATCOPHARM.NS","GRANULES.NS","JBCHEPHARM.NS",
"CLEAN.NS","ANURAS.NS","ROSSARI.NS","GALAXYSURF.NS","VINATIORGA.NS","SUPRAJIT.NS","SANSERA.NS","CRAFTSMAN.NS",
"JINDALSTEL.NS","SAIL.NS","NMDC.NS","NATIONALUM.NS","HINDALCO.NS","VEDL.NS","JSWSTEEL.NS","TATASTEEL.NS",
"GMRINFRA.NS","IRB.NS","PNCINFRA.NS","HGINFRA.NS","KNRCON.NS","ASHOKA.NS","JAYNECO.NS","WELSPUNLIV.NS",
"TRIDENT.NS","VTL.NS","RAYMOND.NS","CENTURYPLY.NS","GREENPANEL.NS","CERA.NS","KAJARIACER.NS","SOMANYCERA.NS",
"FINCABLES.NS","RRKABEL.NS","HAVELLS.NS","BAJAJELEC.NS","ORIENTELEC.NS","SYMPHONY.NS","BAJAJHIND.NS",
"SHRIRAMFIN.NS","M&MFIN.NS","CHOLAFIN.NS","SUNDARMFIN.NS","MASFIN.NS","FIVESTAR.NS","APTUS.NS","HOMEFIRST.NS",
"STARHEALTH.NS","NIVA.NS","GICRE.NS","NIACL.NS","ICICIGI.NS","HDFCAMC.NS","UTIAMC.NS","NAM-INDIA.NS","ANGELONE.NS","CDSL.NS","BSE.NS","MCX.NS",
"KEC.NS","KALPATPOWR.NS","THERMAX.NS","TRIVENI.NS","PRAJIND.NS","ELECON.NS","GMMPFAUDLR.NS","TIMKEN.NS","SKFINDIA.NS","SCHAEFFLER.NS"
]

def get_fundamental_score(ticker):
    try:
        info = yf.Ticker(ticker).info
        score = 0
        roe = (info.get('returnOnEquity',0) or 0)*100
        roce = (info.get('returnOnCapitalEmployed',0) or 0)*100
        de = info.get('debtToEquity',99) or 99
        sales_g = (info.get('revenueGrowth',0) or 0)*100
        profit_g = (info.get('earningsGrowth',0) or 0)*100
        promoter = (info.get('heldPercentInsiders',0) or 0)*100
        if roe > 15: score += 20
        if roce > 15: score += 20
        if de < 0.5: score += 15
        if sales_g > 12: score += 15
        if profit_g > 15: score += 15
        if promoter > 50: score += 15
        return score, {'ROE':round(roe,1),'ROCE':round(roce,1),'D/E':round(de,2)}, info.get('currentPrice',0)
    except: return 0, {}, 0

def check_pattern(df):
    if len(df) < 30: return "No Pattern"
    last_20 = df.tail(20)
    highs = last_20['High'].values; lows = last_20['Low'].values
    high_range = (max(highs)-min(highs))/max(highs)*100
    low_trend = (lows[-1]-lows[0])/lows[0]*100
    if high_range < 3 and low_trend > 4: return "Ascending Triangle"
    pole_gain = (df['Close'].iloc[-15]-df['Close'].iloc[-30])/df['Close'].iloc[-30]*100
    flag_range = (df['High'].tail(10).max()-df['Low'].tail(10).min())/df['Close'].iloc[-1]*100
    if pole_gain > 10 and flag_range < 4: return "Flag & Pole"
    return "No Pattern"

def scan():
    results=[]
    for ticker in STOCKS:
        try:
            f_score, f_det, price = get_fundamental_score(ticker)
            if price==0 or price>1000: continue
            if f_score < 70: continue
            df = yf.download(ticker, period="6mo", interval="1d", progress=False, auto_adjust=True)
            if df.empty or len(df)<50: continue
            if isinstance(df.columns, pd.MultiIndex): df.columns=df.columns.get_level_values(0)
            df['EMA50']=df['Close'].ewm(span=50).mean()
            df['EMA200']=df['Close'].ewm(span=200).mean()
            delta=df['Close'].diff(); gain=delta.where(delta>0,0).rolling(14).mean(); loss=-delta.where(delta<0,0).rolling(14).mean()
            df['RSI']=100-(100/(1+gain/loss))
            last=df.iloc[-1]
            if not (last['Close']>last['EMA50'] and last['Close']>last['EMA200']): continue
            if not (50 < last['RSI'] < 70): continue
            if df['Volume'].tail(5).mean() < df['Volume'].tail(20).mean()*1.2: continue
            pattern=check_pattern(df)
            if pattern=="No Pattern": continue
            entry=round(float(last['Close']),2)
            target=round(entry*1.04,2); stoploss=round(entry*0.99,2) # SL 1% - 2% pahije asel tar 0.99 la 0.98 kar
            results.append({'Stock':ticker.replace('.NS',''),'Price':entry,'Fund Score':f_score,'ROE%':f_det.get('ROE'),'Pattern':pattern,'RSI':round(float(last['RSI']),1),'Entry':entry,'Target (4%)':target,'Stoploss (1%)':stoploss,'Holding':'2-3 Months'})
            print(f"FOUND {ticker} {pattern} {f_score}")
        except Exception as e: print(e); continue
    df_out=pd.DataFrame(results)
    if not df_out.empty: df_out=df_out.sort_values('Fund Score',ascending=False)
    filename=f"Weekly_Swing_Signals_{datetime.now().strftime('%Y-%m-%d')}.xlsx"
    df_out.to_excel(filename,index=False)
    token=os.getenv('TELEGRAM_BOT_TOKEN'); chat_id=os.getenv('TELEGRAM_CHAT_ID')
    if token and chat_id and not df_out.empty:
        msg=f"📊 *Weekly Mid/Smallcap Scan*\nFound: {len(df_out)} Stocks\nPrice<1000 | Fund>=70 | Target 4% | SL 1%\n\n"
        for _,r in df_out.head(10).iterrows():
            msg+=f"✅ *{r['Stock']}* Rs.{r['Price']} | {r['Pattern']} | Score {r['Fund Score']}\nEntry {r['Entry']} | Target {r['Target (4%)']} | SL {r['Stoploss (1%)']}\n\n"
        requests.post(f"https://api.telegram.org/bot{token}/sendMessage", data={'chat_id':chat_id,'text':msg,'parse_mode':'Markdown'})
    print(f"Done - {len(df_out)} found")
    return df_out

if __name__=="__main__": scan()