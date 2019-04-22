## 준비작업 - hdf5r 패키지 설치

먼저 R에서 h5 파일을 다룰 수 있게 해주는 "hdf5r" 이란 패키지의 설치가 필요합니다. 이 패키지는 h5 형식의 파일을 열고 작성할 수 있게 해주는 핵심적인 역할을 합니다. 

패키지의 설치 방법: 아래의 코드를 R 콘솔에서 실행하면 됩니다.

```
install.packages("hdf5r")
library(hdf5r)
```

## R에서 주식 종목 데이터를 읽어와 h5 형식으로 만들기

전체 주식 종목들을 h5 파일로 만들 경우 약 400mb 정도의 파일이 나오기 때문에, 삼성전자(005930)와 LG전자(066570)의 데이터를 예시로 h5 파일을 만들어 보겠습니다.

### 1. 주식 종목 데이터 읽어서 확인하기 

먼저 R의 기본 함수인 `read.csv()`함수를 이용해 삼성전자 데이터를 R로 읽어와 줍니다. 깃허브에서 데이터를 읽어온 다음 `head()` 함수로 확인해 줍니다. 확인해보면 삼성전자 종목의 날짜 정보가 담긴 Date 열이 첫 번째로 나타납니다. 그리고 2~7번째 열에 시가(Open), 고가(High), 저가(Low), 종가(Close), 거래량(Volume), 수정종가(Adj.Close)에 대한 데이터를 확인할 수 있습니다.

```
stock_005930 <- read.csv(file =  "https://raw.githubusercontent.com/LOPES-HUFS/Korea_Stocks_for_HDF5/master/stocks/005930.csv", header = TRUE, stringsAsFactors=FALSE)

head(stock_005930)
```

### 2. 새로운 h5 파일 만들고, 그 안에 그룹 만들기  

`H5File$new()`함수를 사용해서 새로운 파일을 만들 수 있습니다. 함수를 사용할 때 () 안에 만들 h5 파일의 이름을 입력합니다. 여기서는 "sample.h5"를 입력 해줍니다. 그리고, () 안에 `mode`인자를 "w"로 설정해 h5 파일을 생성할 수 있습니다. 이 방법으로 만들어진 sample.h5 파일은 R 콘솔의 기본 디렉토리에 저장됩니다. 기본 디렉토리는 `dir()`함수로 확인할 수 있습니다. 이제 그룹을 만들 차례입니다. 그룹을 만들기에 앞서 이후에 입력할 LG전자 데이터와 구분하기 위해 삼성전자의 종목코드를 그룹 이름으로 사용해 그룹을 만들어줍니다. h5 파일 내 그룹은 `file.h5$create_group()` 함수를 사용하여 만들 수 있습니다. 함수 안에 name 인자를 통해 그룹의 이름을 지정할 수 있습니다. 여기서는 "_005930"를 그룹의 이름으로 사용했습니다.

```
file.h5 <- H5File$new("sample.h5", mode="w")
dir()
stock.grp <- file.h5$create_group(name= "_005930")
```

### 3. 그룹 안에 데이터 입력하기 

h5 파일을 만들고 데이터를 입력할 그룹을 만들었지만 아직 가장 중요한 과정인 데이터의 입력 과정이 남아 있습니다. 데이터를 입력하려면 먼저 h5의 폴더 안의 파일 역할을 하는 계층을 만들어야 합니다. 여기서 계층은 폴더 안에 들어 있는 파일과 같은 역할이라 생각하면 됩니다. 즉 h5 안에 그룹이라는 폴더가 있고 그 안에 data와 index 같은 파일이 있는 것입니다. 입력해야할 데이터는 2가지로 삼성전자의 데이터 중 날짜 데이터와 시가와 종가를 비롯한 종목의 가격에 대한 데이터들로 나누어 볼 수 있습니다. 이렇게 데이터를 구분하는 이유는 하나의 계층에는 같은 형식의 데이터만 입력될 수 있기 때문입니다. 따라서 문자열인 날짜 데이터와 숫자인 종목의 주가 데이터로 나누어 입력되어야 합니다.

이제 삼성전자의 시가(Open)부터 수정종가(Adj.Close)까지 데이터를 `matrix()` 함수로 변환해서 삼성전자 그룹의 'data' 계층으로 넣어줍니다. 마찬가지로 삼성전자의 날짜 데이터인 Date 열도 `matrix()` 함수로 변환해서 'index'란 계층을 만들어 넣어줍니다. 이외에도 데이터를 분리해서 저장하고 싶다면 그룹 변수에 [[계층이름]] 방식으로 새로운 계층을 만들 수 있습니다. 물론 새로운 계층에 데이터를 입력할 때는 반드시 입력되는 데이터의 형식들이 같아야 합니다. 참고로 데이터 입력시 `Dataframe`이 아닌 `matrix` 함수를 사용하는 이유는 데이터의 열 이름(colnames)을 제외하기 위해서 입니다. 이런 방식으로 데이터에서 열 이름을 제외하면 입력하는 데이터의 형식을 맞추기가 편리합니다. 물론 이렇게 제외된 열 이름들은 이후 계층의 속성으로 따로 입력할 수 있기 때문에 걱정할 필요가 없습니다.

```
stock.grp[['data']] <- as.matrix(stock_005930[,2:7])
stock.grp[['index']] <- as.matrix(stock_005930[,1])
``` 

### 4. 그룹 안에 입력된 데이터의 정보 입력하기 

일반적으로 데이터를 사용하기 위해서는 그 데이터가 무엇에 대한 것인지를 알아야 합니다. h5 파일도 마찬가지로 그 안의 데이터를 사용하려면 그룹 이름과 그룹 안의 데이터가 무엇인지에 대한 정보가 필요합니다. 그러므로 Dataframe 형식에서 열 이름으로 데이터의 정보를 표시하듯, 각 계층에 입력된 데이터에 대한 정보를 입력해주어야 합니다. 아래와 같은 코드를 통해 각 계층에 입력된 데이터의 열 이름을 입력할 수 있습니다. 아래의 코드 중 "colnames" 대신 "rownames"를 입력할 경우 행 이름에 대한 정보도 입력할 수 있습니다. 

```
h5attr(stock.grp[["data"]], "colnames") <- colnames(stock_005930)[2:7]
h5attr(stock.grp[["index"]], "colnames") <- colnames(stock_005930)[1]
```

이렇게 h5 파일에 삼성전자의 데이터 입력이 완료되었습니다. 

### 5. 반복되는 과정 함수로 만들기  

본래 h5 파일에 데이터의 입력이 완료되면 입력된 자료가 수정되지 않도록 파일을 닫아야 합니다. 그러나, 저희는 LG전자 데이터도 넣어야하기 때문에 아직 h5 파일을 닫는 것은 이릅니다. 위와 같은 과정을 반복하기 위해 함수로 만들어 LG전자의 경우에 적용해 보겠습니다. 

```
create_h5_file <- function(stocknumber){
    file_path <- paste("https://raw.githubusercontent.com/LOPES-HUFS/Korea_Stocks_for_HDF5/master/stocks/",stocknumber,".csv",sep="")
    stock_temp <- read.csv(file = file_path, header = TRUE, stringsAsFactors=FALSE)
    data_name <- paste("_",stocknumber,sep = "")
    stock.grp <- file.h5$create_group(data_name)
    stock.grp[['data']] <- as.matrix(stock_temp[,2:7])
    stock.grp[['index']] <- as.matrix(stock_temp[,1])
    h5attr(stock.grp[["data"]], "colnames") <- colnames(stock_temp)[2:7]
    h5attr(stock.grp[["index"]], "colnames") <- colnames(stock_temp)[1]
}
```

위의 코드로 만들어진 함수는 데이터를 읽고, 그룹을 만들고, 그룹 안에 데이터를 입력하고, 입력된 데이터의 정보를 추가하는 과정을 반복합니다. 

### 6. 함수 적용해보기

이제 만들어진 함수에 LG전자의 종목코드를 넣어 h5 파일에 추가 데이터 입력을 해보겠습니다. LG전자의 종목코드인 066570를 함수에 넣고 실행합니다. 에러가 발생하지 않으므로 함수가 무사히 작동한 것으로 보입니다. 물론 이후 작성한 파일을 열어 종목 데이터가 제대로 입력된 것인지 다시 확인할 것입니다. 이제 h5 파일에 데이터 입력을 마쳤으니 파일을 닫아 입력된 데이터를 수정할 수 없게 만들어야 합니다. `file.h5$close_all()`이란 함수로 파일을 닫아줍니다.

```
create_h5_file("066570")

file.h5$close_all()
```

## 만들어진 h5 파일 사용하기  

### 1. 작성한 h5 파일 읽기

입력된 데이터의 확인을 위해서 작성한 h5 파일을 읽어와 줍니다. h5 파일을 읽을 때 역시 작성할 때와 똑같은 함수인 `H5File$new()` 함수를 사용합니다. 단지 `mode`인자를 "r+" 로 바꾼다 점 외에는 새로 파일을 쓸 때와 차이가 없습니다. 파일을 읽어온 후 `names()` 함수로 삼성전자와 LG전자 두 개의
그룹이 있는지 확인해 줍니다.

```
file.h5 <- H5File$new("Sample.h5", mode="r+")

names(file.h5)
```

### 2. 그룹 안에 입력된 데이터 확인하기

먼저 삼성전자 그룹의 시가와 종가를 비롯한 데이터에 접근해보겠습니다. hdf5 형식은 마치 폴더와 파일과 같은 구조로 자료를 저장하기 때문에 그룹 안의 데이터에 접근하려면 "_005930/data" 와 같이 "그룹이름/계층이름"의 방식으로 접근해야 합니다. "data" 계층에 있는 데이터를 가져왔으면 해당 데이터가 무엇에 대한 것인지를 나타내는 열 정보 또한 가져와야 합니다. 열 정보를 입력했을 때와 마찬가지 방식으로 `h5attr()` 함수를 사용해 열 이름을 가져옵니다.
이렇게 h5 파일에서 다시 만들어진 삼성전자의 데이터를 확인해 봅시다.   
```
samsung_data <- file.h5[["_005930/data"]][,]

colnames(samsung_data) <- h5attr(file.h5[["_005930/data"]],"colnames")

head(samsung_data)
```

### 3. 날짜 데이터 읽어와 학인하기 

시가와 종가 등의 데이터를 읽어온 방식과 마찬가지로 날짜 열도 읽어와 삼성전자 데이터를 새롭게 만들어줍니다. 새로 만든 삼성전자 데이터를 `head()` 함수로 확인합니다.

```
samsung_index <- file.h5[["_005930/index"]][,]

stock_samsung <- data.frame(Date=as.Date(samsung_index),samsung_data)

head(stock_samsung)
```

LG전자의 경우도 같은 방식으로 그룹의 이름만 바꾸어 데이터가 잘 입력된 것인지 확인하실 수 있습니다. 

## h5 파일에서 읽어온 종목데이터를 이용해 캔들 차트(candlestick chart) 그려보기

종목데이터는 다양하게 활용할 수 있지만, 간단하게 h5 파일에서 뽑아서 만든 종목데이터를 가지고 캔들 차트를 그려보는 것을 소개하겠습니다. 종목데이터로 캔들 차트 그리기 위해서는 "plotly" 나 "tidyquant"와 같은 패키지가 필요합니다. 여기서는 "plotly" 패키지를 이용할 것입니다. 캔들 차트를 그리는 방법은 간단합니다. 다음은 plotly 함수를 이용해 캔들 차트를 그리는 코드입니다.

```
install.packages("plotly")
library(plotly)

plot_ly(tail(stock_samsung,30),x=~Date,type="candlestick",
        open = ~Open, close = ~Adj.Close,
        high = ~High, low = ~Low) %>% layout(title = "Samsung month candle chart",xaxis=list(title = "Date"),yaxis=list(title = "Adj.Close"))
``` 

![Rplot](https://user-images.githubusercontent.com/19144813/56485009-3c2be280-650d-11e9-9d09-9c63efe0f6df.png)