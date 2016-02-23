New action for jsr223 script:

1. Openhab.getJsr223Action()
2. reloadTriggers(MyRuleInstance)

###1 - Openhab.getJsr223Action()
This is only to get the action class. I try to add it to the regular action class(`getAction()`), but it dit not work.

###2 - reloadTriggers(MyRuleInstance)
You can make the engine reload your trigger. This can be useful if you need to change trigger on the fly.

*test.groovy*
```
import org.openhab.core.jsr223.internal.shared.*
import org.openhab.core.items.ItemRegistry
import org.openhab.core.library.types.*

//reloadTrigger test
class TestImpl implements Rule {
    static ItemRegistry itemRegistry
    static Class pe
    def logger = Openhab.getLogger('Test')
    def jsr = Openhab.getJsr223Action()
    def instance = this
    boolean isStop = false

    TestImpl() {
        logger.info('Test init')
    }

    java.util.List<EventTrigger> getEventTrigger() {
        def myTrigger = []
        myTrigger << new StartupTrigger()
        if(isStop){
            myTrigger << new ShutdownTrigger()
        }
        return myTrigger
    }

    void execute(Event event) {
        logger.info('test executed!')
        //you can change your logic to have different eventTrigger...
        isStop = true
        jsr.reloadTriggers(instance)
        //your new trigger are now operational.
    }


}

RuleSet getRules() {
    return new RuleSet(new TestImpl())
}

TestImpl.itemRegistry = this.ItemRegistry
TestImpl.pe = this.PersistenceExtensions 
```