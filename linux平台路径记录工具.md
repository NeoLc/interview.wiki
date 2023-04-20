**依赖库：**

https://github.com/CLIUtils/CLI11

https://github.com/nlohmann/json

```c++
#include <iostream>
#include <string>
#include <vector>
#include <fstream>
#include <stdio.h>
#include <stdlib.h>

#include "json.hpp"
#include "CLI11.hpp"

using namespace std;
using json = nlohmann::json;

#ifdef DEBUG
#define log(fmt, args...) printf(fmt, ##args);
#define logd(fmt, args...) printf("[ D ][%s:%d] " fmt "\n", __func__, __LINE__, ##args);
#define logw(fmt, args...) printf("[ W ][%s:%d] " fmt "\n", __func__, __LINE__, ##args);
#define loge(fmt, args...) printf("[ E ][%s:%d] " fmt "\n", __func__, __LINE__, ##args);
#else
#define log(fmt, args...)
#define logd(fmt, args...)
#define logw(fmt, args...)
#define loge(fmt, args...)
#endif

#define PATH_RECORD_FILE "/home/lichuang/bin/path_recorder/paths.json"

/*
* TODO Feature:
* 1.remove duplication path
* 2.index optimize
* 3.path color
* 4.delete all record
*/

class PathRecorder {
public:
    static PathRecorder& getInstance() {
        static PathRecorder pathRecorder;
        return pathRecorder;
    }

public:
    void recordPath(const string& path) {
        // FIXME: memeory leak.
        path_ = string(realpath(path.c_str(), NULL));
        string key = to_string(getIndex());
        json_[key] = path_;
        update();
    }

    void showPathRecord() const {
        for (auto it : json_.items()) {
            //log("[%s]", it.key().c_str());
            //log("[%s] %s", it.key().c_str(), it.value().c_str());
            // TODO: use log replace std::cout.
            cout << "[" << it.key() << "]" << " " << it.value() << endl;
        }
    }

    void deleteRecord(const vector<int> vec) {
        for (auto k : vec) {
            json_.erase(to_string(k));
        }
        update();
    }

private:
    int getIndex() const {
        int index = 0;
        for (auto it : json_.items()) {
            if (stoi(it.key()) > index)
                index = stoi(it.key());
        }
        return index+1;
    }

    void update() {
        logd("json: %s", json_.dump().c_str());

        file_.close();
        file_.open(PATH_RECORD_FILE, ios::out | ios::trunc);
        file_ << json_.dump();
        file_.close();
    }

private:
    PathRecorder() {
        file_.open(PATH_RECORD_FILE, ios::in | ios::out);
        if (file_.is_open()) {
            string data;
            string line;
            while (std::getline(file_, line)) {
                data += line;
            }
            if (!(data.empty())) {
                json_ = json::parse(data);
            }
        }
    }

    ~PathRecorder() {}
    PathRecorder(const PathRecorder*) = delete;
    PathRecorder operator=(const PathRecorder*) = delete;

private:
    string path_;
    json json_;
    fstream file_;
};

int args_parse_by_cli11(int args, char** argv)
{
    CLI::App app{"pr - path recorder tools"};

    vector<int> vec;
    app.add_option("-d", vec, "delete a record use index");

    bool ls = false;
    app.add_flag("-l", ls, "list all path record");

    string path;
    app.add_option("path", path, "path to record");

    CLI11_PARSE(app, args, argv)

    PathRecorder &pathRecorder = PathRecorder::getInstance();

    if (vec.size() > 0) {
        logd("pr -d ");
        for (auto d : vec) {
            logd("    %d", d);
        }
        pathRecorder.deleteRecord(vec);
    } else if (ls) {
        logd("pr -l");
        pathRecorder.showPathRecord();
    } else if (!(path.empty())) {
        logd("pr %s", path.c_str());
        pathRecorder.recordPath(path);
    } else {
        log("%s", app.help().c_str());
        return -1;
    }

    return 0;
}

int main(int args, char **argv)
{
    return args_parse_by_cli11(args, argv); ;
}
```