# TeamMember

The `TeamMember` class represents a user that may contribute to a `Taskframe`. TeamMembers may have different roles:
* `"worker"`: may only submit answers to tasks
* `"reviewer"`: may review answers from workers (and also submit answers themselves)
* `"admin"`: may change taskframe settings

## List
List all team members of a given `Taskframe`. The list is paginated. This is a classmethod.
### Signature:
```
@classmethod
def list(cls, taskframe_id=None, offset=0, limit=25):
```
#### Parameters:
* taskframe_id
* offset
* limit
#### Return value:
List of `TeamMember` instances.

### Example:
```
TeamMember.list(taskframe_id="XXXXXX")
```
