## viper: Dependencies and bloat
There are [several issues](https://github.com/knadh/koanf#alternative-to-viper) with spf13/viper, but the biggest one, after the case-insensitive behaviour is the large number of dependencies that are hardcoded in the core. This bloat is illustrated below with two simple programs, one in koanf and one in viper, that read a JSON file and prints the keys. The viper binary is 313% bigger than the koanf one. A simple encoding/json example is also included to serve as a baseline.

### koanf - 2.9 MB
```go
package main

import (
	"log"

	"github.com/knadh/koanf"
	"github.com/knadh/koanf/parsers/json"
	"github.com/knadh/koanf/providers/file"
)

func main() {
	var k = koanf.New(".")

	// Load JSON config.
	if err := k.Load(file.Provider("mock/mock.json"), json.Parser()); err != nil {
		log.Fatalf("error loading config: %v", err)
	}

	k.Print()
}
```

### viper - 12 MB
```go
package main

import (
	"fmt"

	"github.com/spf13/viper"
)

func main() {
	viper.SetConfigFile("mock/mock.json")
	viper.ReadInConfig()
	fmt.Println(viper.AllKeys())
}
```

### encoding/json - 2.6 MB
```go
package main

import (
	"encoding/json"
	"fmt"
	"io/ioutil"
)

func main() {
	b, _ := ioutil.ReadFile("/home/kailash/code/go/my/knadh/koanf/mock/mock.json")
	var v map[string]interface{}
	json.Unmarshal(b, &v)
	fmt.Println(v)
}
```