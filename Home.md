### Example code

Given the JSON

    {
      "id": 12345,
      "title": "JSON Downloader example",
      "subject": "Standard download-and-parse example",
      "image": "https://pbs.twimg.com/profile_images/731833941703950337/cl2cvkAL.jpg"
    }

And a model

    struct Example {
        let id: Int,
        let title: String,
        let subject: String,
        let image: URL
    }

To create an instance of the model add JSON parsing

    extension Example: JSONConstructible {
        init?(_ json: JSONFormat) {
            let parser = JSONParser(from: json)

            do {
                self.id      = try parser.fetch("id")
                self.title   = try parser.fetch("title")
                self.subject = try parser.fetch("subject")
                self.image   = try parser.fetch("image") { URL(string: $0) }
            }
            catch {
                return nil
           }
        }
    }

And then download

    let config = HTTP.Config(method: .get)
    HTTP.download(url: your-rest-endpoint,
                  config: config,
                  downloader: NetworkDownloader()) { (result: DownloadResult<Example>) in 
        switch result {
        case .success(let example):
            print(example.title)

        case .failure(let error):
            print(error)
        }
    }


