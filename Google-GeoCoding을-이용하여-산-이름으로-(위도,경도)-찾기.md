## JSON 가내 수공업 후기

클론 대상인 올라 에서는 100대 명산만을 제공하고 있는데, 이번 프로젝트에서 올라와의 주요 차별점 중 하나가 표시하는 산의 갯수가 더 많다는 것이었다.
더욱 더 많은 산 위치를 표시하기 위한 API를 찾아 본 결과, 대한민국의 산 정보 3300여개를 보유한 JSON 파일을 찾는데 성공했다.
하지만 위치(위도와 경도)와 산 이름이 같이 표기되지 않아 어떻게든 위치 정보를 직접 만들어야 했다!

방법은 크게 4가지가 있었다.

1. **하나하나 위도와 경도를 수작업으로 입력**
  - 시간이 많이 들고 작업 할 수 있는 양이 한정적이다. 무엇보다 프로그래머 답지 못하다.
2. **CoreLocation 안에 탑재된 GeoCoding 사용** 
  - 간편하긴 하지만 한국의 산 이름으로만 검색 했을 시 아주 유명한 산이 아니면 정확도가 매우 떨어졌고, 리퀘스트 제한이 심했다. [애플 가이드라인](https://developer.apple.com/documentation/corelocation/clgeocoder)에 따르면 유저 액션 하나당 리퀘스트 하나, 혹은 1분에 하나를 권장하고 있다. 국내에서는 쓰기 힘들것으로 보인다.
3. **네이버 Map API GeoCoding** 
  - 국내 사이트에서 만든것이라 정확도가 높을것이라 기대했으나, 정확한 주소 (ex. OO리 OO읍 무슨무슨 산)를 요구했다. 산 API에 소재지 정보를 포함하고 있긴 했지만, 정확한 검색은 어렵다고 판단해 패스했다.

결국, OO산 이라고 대충 검색해도 상당한 정확도를 자랑하는 **Google GeoCoding**을 선택하게 되었다.

## 구현

일단 갖고있는 JSON파일부터 디코딩 할 필요가 있었다. [QuickType](https://app.quicktype.io)을 이용해 앱 내에서 쓸만 한 정보만 간편하게 생성할 수 있었다.

```swift
struct MountainInfo: Codable {
    let mountainName, mountainRegion, mountainHeight, mountainShortDescription: String
    
    enum CodingKeys: String, CodingKey {
        case mountainName = "MNTN_NM"
        case mountainRegion = "MNTN_LOCPLC_REGION_NM"
        case mountainHeight = "MNTN_HG_VL"
        case mountainShortDescription = "DETAIL_INFO_DTCONT"
    }
    
    
    static func loadFromJson() -> [MountainInfo] {
        
        guard let dataAsset = NSDataAsset(name: "Mountains"),
              let decodedObjects = try? JSONDecoder().decode([MountainInfo].self, from: dataAsset.data) else {
                  return []
              }
        return decodedObjects
    }
}
```

다음으로는 구글 GeoCoding API에서 반환하는 객체를 맵핑 할 객체도 필요했다. 이 역시 QuickType으로 간편하게 만들 수 있었다. 여기에서 위도와 경도값만을 사용 할 것이다.

```swift
struct GeoCodeDTO: Codable {
    let results: [Result]
    let status: String
    
    enum CodingKeys: String, CodingKey {
        case results = "results"
        case status = "status"
    }
}

// MARK: - Result
struct Result: Codable {
    let addressComponents: [AddressComponent]
    let formattedAddress: String
    let geometry: Geometry
    let placeID: String
    let plusCode: PlusCode
    let types: [String]

    enum CodingKeys: String, CodingKey {
        case addressComponents = "address_components"
        case formattedAddress = "formatted_address"
        case geometry
        case placeID = "place_id"
        case plusCode = "plus_code"
        case types
    }
}

// MARK: - AddressComponent
struct AddressComponent: Codable {
    let longName, shortName: String
    let types: [String]

    enum CodingKeys: String, CodingKey {
        case longName = "long_name"
        case shortName = "short_name"
        case types
    }
}

// MARK: - Geometry
struct Geometry: Codable {
    let location: Location
    let locationType: String
    let viewport: Viewport

    enum CodingKeys: String, CodingKey {
        case location
        case locationType = "location_type"
        case viewport
    }
}

// MARK: - Location
struct Location: Codable {
    let lat, lng: Double
}

// MARK: - Viewport
struct Viewport: Codable {
    let northeast, southwest: Location
}

// MARK: - PlusCode
struct PlusCode: Codable {
    let compoundCode, globalCode: String

    enum CodingKeys: String, CodingKey {
        case compoundCode = "compound_code"
        case globalCode = "global_code"
    }
}

```

마지막으로 산 정보와 위치정보를 가진 MountainWithLocation 객체를 정의해주었다.
```swift
struct MountainWithLocation: Codable {
    let mountain: MountainInfo
    let latitude: Double
    let longitude: Double
    
    enum CodingKeys: String, CodingKey {
        case mountain = "mountain"
        case latitude = "latitude"
        case longitude = "longitude"
    }
}
```

다음으로 Google GeoCoder API 에서 산이름을 검색하여 응답을 받아오는 객체를 정의해 주었다. Paw 에서 생성해준 요청코드를 바탕으로 작성하였다.
```swift
class GeoCoder {

    //받은 응답을 MountainWithLocation 객체 형태로 저장한다.
    var mountainsWithLocation: [MountainWithLocation?] = []
    
    func sendRequest(for mountain: MountainInfo) {
        let sessionConfig = URLSessionConfiguration.default
        let session = URLSession(configuration: sessionConfig, delegate: nil, delegateQueue: nil)

        guard var URL = URL(string: "https://maps.googleapis.com/maps/api/geocode/json") else { return }
        let URLParams = [
            "address": "\(mountain.mountainName)",
            "key": "작고 소중한 API KEY",
            "language": "ko",
        ]
        URL = URL.appendingQueryParameters(URLParams)
        var request = URLRequest(url: URL)
        request.httpMethod = "GET"

        let task = session.dataTask(with: request, completionHandler: { (data: Data?, response: URLResponse?, error: Error?) -> Void in
            if (error == nil) {
                // Success
                if let data = data {
                    let dto = try? JSONDecoder().decode(GeoCodeDTO.self, from: data)
                    // 검색해도 위치정보가 나오지 않을 경우 nil을 배열에 추가한다.
                    if  dto?.results.first?.geometry.location.lat == nil || dto?.results.first?.geometry.location.lng == nil {
                        self.mountainsWithLocation.append(nil)
                        return
                    }

                    guard let latitude = dto?.results.first?.geometry.location.lat,
                          let longitude = dto?.results.first?.geometry.location.lng else {
                              return
                          }

                    let mountainWithLocation = MountainWithLocation(mountain: mountain, latitude: latitude, longitude: longitude)
                    self.mountainsWithLocation.append(mountainWithLocation)
                }
                let statusCode = (response as! HTTPURLResponse).statusCode
                print("URL Session Task Succeeded: HTTP \(statusCode)")
            }
            else {
                // Failure
                print("URL Session Task Failed: %@", error!.localizedDescription);
            }
        })
        task.resume()
        session.finishTasksAndInvalidate()
    }
}


protocol URLQueryParameterStringConvertible {
    var queryParameters: String {get}
}

extension Dictionary : URLQueryParameterStringConvertible {
    /**
     This computed property returns a query parameters string from the given NSDictionary. For
     example, if the input is @{@"day":@"Tuesday", @"month":@"January"}, the output
     string will be @"day=Tuesday&month=January".
     @return The computed parameters string.
    */
    var queryParameters: String {
        var parts: [String] = []
        for (key, value) in self {
            let part = String(format: "%@=%@",
                String(describing: key).addingPercentEncoding(withAllowedCharacters: .urlQueryAllowed)!,
                String(describing: value).addingPercentEncoding(withAllowedCharacters: .urlQueryAllowed)!)
            parts.append(part as String)
        }
        return parts.joined(separator: "&")
    }
    
}

extension URL {
    /**
     Creates a new URL by adding the given query parameters.
     @param parametersDictionary The query parameter dictionary to add.
     @return A new URL.
    */
    func appendingQueryParameters(_ parametersDictionary : Dictionary<String, String>) -> URL {
        let URLString : String = String(format: "%@?%@", self.absoluteString, parametersDictionary.queryParameters)
        return URL(string: URLString)!
    }
}


```

이제 위 객체를 사용하여 바탕화면에 실제로 JSON을 만들어 준다.
```swift
        let mountains = MountainInfo.loadFromJson()
        
        let geoCoder = GeoCoder()
        for index in 0..<mountains.count {
            let selectedMountain = mountains[index]
            geoCoder.sendRequest(for: selectedMountain)
            //연속적으로 요청을 보냈을 시 연결이 끊어져 인위적으로 딜레이를 줘 해결했다.
            sleep(1)
        }
        while geoCoder.mountainsWithLocation.count != mountains.count {
            /* 응답 갯수가 요청갯수와 동일할때 까지 기다린다.  좋은 방법은 아닌듯 하지만 프로젝트에 포함할 코드도 아니고
               일단 JSON 파일을 생성하고 추가적인 네트워크 동작이 없을 예정이므로 사용했다.
            */
        }
        //배열에서 nil을 제거해준다.
        let validMountains = geoCoder.mountainsWithLocation.compactMap{$0}
        let encoder = JSONEncoder()
        encoder.outputFormatting = .prettyPrinted
        if let jsonData = try? encoder.encode(validMountains),
           let jsonString = String(data: jsonData, encoding: String.Encoding.utf8) {
            
            let pathWithFilename = URL(string: "file:///Users/jiwonyoon/Desktop/")?.appendingPathComponent("MountainsWithLocation.json")
            print(pathWithFilename)
            guard let pathWithFileName = pathWithFilename else {return}
            do {
                
                try jsonString.write(to: pathWithFileName,
                                     atomically: true,
                                     encoding: .utf8)
            } catch {
                // Handle error
            }
        }
```

이렇게 원하는 정보를 담은 JSON 파일을 생성 하게 되었다.

## 문제점

하지만 예상치 못한 문제들이 있었는데, 다음과 같다.  

1. 같은 산이 여러 지역에 걸쳐 있을 수 있었다.  예를들어 가리산의 경우 강원도와 경기도에 걸쳐 존재하는 산이기 때문에 이름은 '가리산'으로 같아도 실질적으로 강원도의 가리산 / 경기도의 가리산 으로 분류가 되고 실제로 정보가 같은 이름, 다른 소재지, 고도, 설명으로 각각 들어가 있다.  
2. JSON 원본에 자체적으로 오류가 있는 산들이 있어 위치좌표가 중국, 일본, 미국 샌프란시스코에 찍혀있는 경우도 있어 이를 필터링 해야 했다.
3. 산 데이터가 무슨 이유에선지 파싱에 실패했다.

## 해결

1. 검색어를 소재지 + 산이름 으로 하여 해결했다. 검색어가 지저분해져 걱정했는데, 구글 검색 알고리즘은 거의 항상 결과를 찾아냈다.
2. 응답에 딸려오는 지역 코드를 검사하여 국외는 필터링했다.
3. 응답에 plusCode 라는 구글이 자체 정의 한 객체가 있는데, 응답에 따라 있을때도 있고 없을때도 있었다.  응답 객체에서 plusCode를 옵셔널로 선언하여 해결했다.

