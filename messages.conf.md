This is how the latest *messages.conf* file looks by default:

    events {
        firstjoin {
            enable=true
            message="&e%player &7has joined for the first time!"
            uniqueplayers {
                message="&e%players &7unique players already joined."
                show=true
            }
        }
        join {
            enable=true
            message="&e%player &7has joined."
        }
        leave {
            enable=true
            message="&e%player &7has left."
        }
    }
    version=1

