
# Architecture

<!--
@startuml highLevelComponents
allowmixing
skinparam componentStyle rectangle

() "Client" as C

component [TCP Listener] as Listener
component [Active Connection Tracker] as Tracker

component "Connection Worker" as ConnWorker {
    component "Connection Handler"
    component "Command Processor"
    component "Protocol Parser"
    component "Context"
}



component "Storage Engine" {
    component "Storage Queue" {
        json "Storage Queue Items" as SQI {
            "request": "StorageCommand",
            "return": "OneshotQueue<Result<Option<Value>>>"
        }
    }

    component "In-memory Hashmap"

}

component "Transaction Engine" as Transactions {
    component "Transaction Queue" as TransactionWriteQueue {
        json "Transaction Queue Items" as TQI {
            "request": "StorageCommand",
            "return": "OneshotQueue<Result<>>"
        }
    }
    frame Workers {
        component "Compaction"
        component "Write-ahead"
    }
    frame Files {
        component "Current log"
        component "Snapshot"
    }
}

"Storage Engine" ==> TransactionWriteQueue
Listener =r=> Tracker : records
Listener ==> ConnWorker : transfers
ConnWorker == "Storage Queue"
C => Listener

@enduml
-->

An overview of the architecture:
![](highLevelComponents.png)
