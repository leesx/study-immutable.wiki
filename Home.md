Welcome to the study-immutable wiki!

参考实例
var nested = Immutable.fromJS({a:{b:{c:[3,4,5]}}});
// Map { a: Map { b: Map { c: List [ 3, 4, 5 ] } } }

var nested2 = nested.mergeDeep({a:{b:{d:6}}});
// Map { a: Map { b: Map { c: List [ 3, 4, 5 ], d: 6 } } }
nested2.getIn(['a', 'b', 'd']); // 6

var nested3 = nested2.updateIn(['a', 'b', 'd'], value => value + 1);
// Map { a: Map { b: Map { c: List [ 3, 4, 5 ], d: 7 } } }

var nested4 = nested3.updateIn(['a', 'b', 'c'], list => list.push(6));
// Map { a: Map { b: Map { c: List [ 3, 4, 5, 6 ], d: 7 } } }

get 只能获取第一层的数据
getIn 可以获取深层次的数据 ，获取路径，以数据的形式表示，['a','b','c']  {a:{b:{c:[1,2,3,4]}}}也就是a->b->c

var obj = {'1':'ds',a:{c:32,d:{f:78863,q:[1,2,3,4]}}}
var map = Immutable.fromJS(obj);
map.updateIn(['a','d','q'],list2.map(v=>v*2)).toJS()

update 只能获取第一层的数据
updateIn 可以获取深层次的数据 ，获取路径，以数据的形式表示，['a','b','c']  {a:{b:{c:[1,2,3,4]}}}也就是a->b->c
var obj = {'1':'ds',a:{c:32,d:{f:78863,q:[1,2,3,4]}}}
var map = Immutable.fromJS(obj);
map.updateIn(['a','d','q'],list2 =>list2.map(v=>v*2)).toJS()

var obj = {'1':'ds',a:{c:32,d:{f:78863,q:[1,2,3,4]}}}
var map = Immutable.fromJS(obj);
map.updateIn(['a','d','q'],list2 => list2.push(5)).toJS()