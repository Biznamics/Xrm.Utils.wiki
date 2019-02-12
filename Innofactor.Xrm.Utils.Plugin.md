<a name='assembly'></a>
## Contents

- [ContainerExtensions](#T-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions')
  - [Associate(container,entity,relatedentity,intersect)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Associate-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-Entity,System-String- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Associate(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity,Microsoft.Xrm.Sdk.Entity,System.String)')
  - [Associate(container,entity,relatedEntities,intersect)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Associate-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-EntityCollection,System-String- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Associate(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity,Microsoft.Xrm.Sdk.EntityCollection,System.String)')
  - [Associate(entity,container,relatedEntities,intersect,batchSize)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Associate-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-EntityCollection,System-String,System-Int32- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Associate(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity,Microsoft.Xrm.Sdk.EntityCollection,System.String,System.Int32)')
  - [Attribute(container,name)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Attribute-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Attribute(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,System.String)')
  - [Convert(container,query)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Convert-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Query-QueryExpression- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Convert(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Query.QueryExpression)')
  - [Create(container,entity)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Create-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Create(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity)')
  - [Delete(container,entity)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Delete-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Delete(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity)')
  - [EndSection()](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-EndSection-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.EndSection(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer)')
  - [Ensure(container,entity,attribute)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Ensure-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,System-String- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Ensure(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity,System.String)')
  - [Entity(container,target)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Entity-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Entity(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity)')
  - [Entity(container,target)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Entity-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-EntityReference- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Entity(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.EntityReference)')
  - [Entity(container,logicalName)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Entity-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Entity(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,System.String)')
  - [Execute(container,request)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Execute-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Messages-RetrieveEntityRequest- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Execute(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Messages.RetrieveEntityRequest)')
  - [Execute(container,request)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Execute-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Messages-RetrieveAttributeRequest- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Execute(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Messages.RetrieveAttributeRequest)')
  - [Log(message,args)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Log-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String,System-Object[]- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Log(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,System.String,System.Object[])')
  - [Merge(container,entity1,entity2)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Merge-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Merge(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity,Microsoft.Xrm.Sdk.Entity)')
  - [Principal(container,principal)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Principal-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Principal(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity)')
  - [Principal(container,principal)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Principal-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-EntityReference- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Principal(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.EntityReference)')
  - [Reload(container,entity)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Reload-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Reload(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity)')
  - [Reload(container,entity,columns)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Reload-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,System-String[]- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Reload(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity,System.String[])')
  - [Reload(container,entity,columns)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Reload-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-Query-ColumnSet- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Reload(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity,Microsoft.Xrm.Sdk.Query.ColumnSet)')
  - [Retrieve(container,reference,columns)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Retrieve-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-EntityReference,System-String[]- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Retrieve(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.EntityReference,System.String[])')
  - [Retrieve(container,reference,columnSet)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Retrieve-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-EntityReference,Microsoft-Xrm-Sdk-Query-ColumnSet- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Retrieve(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.EntityReference,Microsoft.Xrm.Sdk.Query.ColumnSet)')
  - [Retrieve(container,entityName,id,columns)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Retrieve-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String,System-Guid,System-String[]- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Retrieve(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,System.String,System.Guid,System.String[])')
  - [Retrieve(container,entityName,id,columnSet)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Retrieve-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String,System-Guid,Microsoft-Xrm-Sdk-Query-ColumnSet- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Retrieve(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,System.String,System.Guid,Microsoft.Xrm.Sdk.Query.ColumnSet)')
  - [RetrieveMultiple(container,query)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-RetrieveMultiple-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Query-QueryBase- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.RetrieveMultiple(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Query.QueryBase)')
  - [RetrieveMultiple(container,entity,attribute,value,columns)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-RetrieveMultiple-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String,System-String[],System-Object[],Microsoft-Xrm-Sdk-Query-ColumnSet- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.RetrieveMultiple(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,System.String,System.String[],System.Object[],Microsoft.Xrm.Sdk.Query.ColumnSet)')
  - [Save(container,entity)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Save-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Save(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity)')
  - [SetState(container,entity,state,status)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-SetState-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,System-Int32,System-Int32- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.SetState(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity,System.Int32,System.Int32)')
  - [StartSection(name)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-StartSection-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.StartSection(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,System.String)')
  - [Update(container,entity)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Update-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.ContainerExtensions.Update(Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer,Microsoft.Xrm.Sdk.Entity)')
- [ContextExtensions](#T-Innofactor-Xrm-Utils-Common-Extensions-ContextExtensions 'Innofactor.Xrm.Utils.Common.Extensions.ContextExtensions')
  - [GetEntityId(context)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContextExtensions-GetEntityId-Microsoft-Xrm-Sdk-IPluginExecutionContext- 'Innofactor.Xrm.Utils.Common.Extensions.ContextExtensions.GetEntityId(Microsoft.Xrm.Sdk.IPluginExecutionContext)')
  - [IsChangedAnyOf(context,attributes)](#M-Innofactor-Xrm-Utils-Common-Extensions-ContextExtensions-IsChangedAnyOf-Microsoft-Xrm-Sdk-IPluginExecutionContext,System-String[]- 'Innofactor.Xrm.Utils.Common.Extensions.ContextExtensions.IsChangedAnyOf(Microsoft.Xrm.Sdk.IPluginExecutionContext,System.String[])')
- [EntityCollectionExtensions](#T-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions 'Innofactor.Xrm.Utils.Common.Extensions.EntityCollectionExtensions')
  - [Add(collection,entity)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Add-Microsoft-Xrm-Sdk-EntityCollection,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.EntityCollectionExtensions.Add(Microsoft.Xrm.Sdk.EntityCollection,Microsoft.Xrm.Sdk.Entity)')
  - [AddRange(collection,entities)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-AddRange-Microsoft-Xrm-Sdk-EntityCollection,Microsoft-Xrm-Sdk-EntityCollection- 'Innofactor.Xrm.Utils.Common.Extensions.EntityCollectionExtensions.AddRange(Microsoft.Xrm.Sdk.EntityCollection,Microsoft.Xrm.Sdk.EntityCollection)')
  - [Contains(collection,item)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Contains-Microsoft-Xrm-Sdk-EntityCollection,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.EntityCollectionExtensions.Contains(Microsoft.Xrm.Sdk.EntityCollection,Microsoft.Xrm.Sdk.Entity)')
  - [Contains(collection,id)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Contains-Microsoft-Xrm-Sdk-EntityCollection,System-Guid- 'Innofactor.Xrm.Utils.Common.Extensions.EntityCollectionExtensions.Contains(Microsoft.Xrm.Sdk.EntityCollection,System.Guid)')
  - [Count(collection)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Count-Microsoft-Xrm-Sdk-EntityCollection- 'Innofactor.Xrm.Utils.Common.Extensions.EntityCollectionExtensions.Count(Microsoft.Xrm.Sdk.EntityCollection)')
  - [Get(collection,id)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Get-Microsoft-Xrm-Sdk-EntityCollection,System-Guid- 'Innofactor.Xrm.Utils.Common.Extensions.EntityCollectionExtensions.Get(Microsoft.Xrm.Sdk.EntityCollection,System.Guid)')
  - [Sort(collection,attributes)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Sort-Microsoft-Xrm-Sdk-EntityCollection,System-String[]- 'Innofactor.Xrm.Utils.Common.Extensions.EntityCollectionExtensions.Sort(Microsoft.Xrm.Sdk.EntityCollection,System.String[])')
  - [ToEntityReferenceCollection(collection)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-ToEntityReferenceCollection-Microsoft-Xrm-Sdk-EntityCollection- 'Innofactor.Xrm.Utils.Common.Extensions.EntityCollectionExtensions.ToEntityReferenceCollection(Microsoft.Xrm.Sdk.EntityCollection)')
- [EntityComparer](#T-Innofactor-Xrm-Utils-Common-Misc-EntityComparer 'Innofactor.Xrm.Utils.Common.Misc.EntityComparer')
  - [#ctor(attributes)](#M-Innofactor-Xrm-Utils-Common-Misc-EntityComparer-#ctor-System-String[]- 'Innofactor.Xrm.Utils.Common.Misc.EntityComparer.#ctor(System.String[])')
  - [SortAttributes](#P-Innofactor-Xrm-Utils-Common-Misc-EntityComparer-SortAttributes 'Innofactor.Xrm.Utils.Common.Misc.EntityComparer.SortAttributes')
  - [Compare(x,y)](#M-Innofactor-Xrm-Utils-Common-Misc-EntityComparer-Compare-Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Misc.EntityComparer.Compare(Microsoft.Xrm.Sdk.Entity,Microsoft.Xrm.Sdk.Entity)')
- [EntityExtensions](#T-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions')
  - [CloneAttributes(entity)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-CloneAttributes-Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.CloneAttributes(Microsoft.Xrm.Sdk.Entity)')
  - [CloneId(entity)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-CloneId-Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.CloneId(Microsoft.Xrm.Sdk.Entity)')
  - [Contains(entity,name,notnull)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-Contains-Microsoft-Xrm-Sdk-Entity,System-String,System-Boolean- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.Contains(Microsoft.Xrm.Sdk.Entity,System.String,System.Boolean)')
  - [GetAttribute\`\`1(entity,attribute,default)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-GetAttribute``1-Microsoft-Xrm-Sdk-Entity,System-String,``0- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.GetAttribute``1(Microsoft.Xrm.Sdk.Entity,System.String,``0)')
  - [IsActive(entity,default)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-IsActive-Microsoft-Xrm-Sdk-Entity,System-Boolean- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.IsActive(Microsoft.Xrm.Sdk.Entity,System.Boolean)')
  - [IsActive(entity)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-IsActive-Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.IsActive(Microsoft.Xrm.Sdk.Entity)')
  - [Merge(container,entity1,entity2)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-Merge-Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.Merge(Microsoft.Xrm.Sdk.Entity,Microsoft.Xrm.Sdk.Entity)')
  - [PropertyLinkedEntity\`\`1(entity,linkedEntityAlias,name,default)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-PropertyLinkedEntity``1-Microsoft-Xrm-Sdk-Entity,System-String,System-String,``0- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.PropertyLinkedEntity``1(Microsoft.Xrm.Sdk.Entity,System.String,System.String,``0)')
  - [RemoveProperty(entity,name)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-RemoveProperty-Microsoft-Xrm-Sdk-Entity,System-String- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.RemoveProperty(Microsoft.Xrm.Sdk.Entity,System.String)')
  - [SetAttribute\`\`1(entity,name,value)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-SetAttribute``1-Microsoft-Xrm-Sdk-Entity,System-String,``0- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.SetAttribute``1(Microsoft.Xrm.Sdk.Entity,System.String,``0)')
  - [SetOwner(entity,user)](#M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-SetOwner-Microsoft-Xrm-Sdk-Entity,System-Guid- 'Innofactor.Xrm.Utils.Common.Extensions.EntityExtensions.SetOwner(Microsoft.Xrm.Sdk.Entity,System.Guid)')
- [EntitySet](#T-Innofactor-Xrm-Utils-Common-Misc-EntitySet 'Innofactor.Xrm.Utils.Common.Misc.EntitySet')
  - [Complete](#P-Innofactor-Xrm-Utils-Common-Misc-EntitySet-Complete 'Innofactor.Xrm.Utils.Common.Misc.EntitySet.Complete')
  - [Post](#P-Innofactor-Xrm-Utils-Common-Misc-EntitySet-Post 'Innofactor.Xrm.Utils.Common.Misc.EntitySet.Post')
  - [Pre](#P-Innofactor-Xrm-Utils-Common-Misc-EntitySet-Pre 'Innofactor.Xrm.Utils.Common.Misc.EntitySet.Pre')
  - [Target](#P-Innofactor-Xrm-Utils-Common-Misc-EntitySet-Target 'Innofactor.Xrm.Utils.Common.Misc.EntitySet.Target')
  - [GetCompleteEntity()](#M-Innofactor-Xrm-Utils-Common-Misc-EntitySet-GetCompleteEntity-Microsoft-Xrm-Sdk-IPluginExecutionContext- 'Innofactor.Xrm.Utils.Common.Misc.EntitySet.GetCompleteEntity(Microsoft.Xrm.Sdk.IPluginExecutionContext)')
- [IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer')
  - [Logger](#P-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer-Logger 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer.Logger')
  - [Service](#P-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer-Service 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer.Service')
- [IPluginExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IPluginExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IPluginExecutionContainer')
  - [Context](#P-Innofactor-Xrm-Utils-Common-Interfaces-IPluginExecutionContainer-Context 'Innofactor.Xrm.Utils.Common.Interfaces.IPluginExecutionContainer.Context')
  - [Provider](#P-Innofactor-Xrm-Utils-Common-Interfaces-IPluginExecutionContainer-Provider 'Innofactor.Xrm.Utils.Common.Interfaces.IPluginExecutionContainer.Provider')
- [MessageName](#T-Innofactor-Xrm-Utils-Common-Constants-MessageName 'Innofactor.Xrm.Utils.Common.Constants.MessageName')
- [MessageProcessingStage](#T-Innofactor-Xrm-Utils-Common-Constants-MessageProcessingStage 'Innofactor.Xrm.Utils.Common.Constants.MessageProcessingStage')
- [OperationsSet1](#T-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet1 'Innofactor.Xrm.Utils.Common.Fluent.Access.OperationsSet1')
- [OperationsSet1](#T-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet1 'Innofactor.Xrm.Utils.Common.Fluent.Attribute.OperationsSet1')
  - [On(target)](#M-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet1-On-Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Fluent.Access.OperationsSet1.On(Microsoft.Xrm.Sdk.Entity)')
  - [On(target)](#M-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet1-On-Microsoft-Xrm-Sdk-EntityReference- 'Innofactor.Xrm.Utils.Common.Fluent.Access.OperationsSet1.On(Microsoft.Xrm.Sdk.EntityReference)')
  - [On(target)](#M-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet1-On-Microsoft-Xrm-Sdk-Entity- 'Innofactor.Xrm.Utils.Common.Fluent.Attribute.OperationsSet1.On(Microsoft.Xrm.Sdk.Entity)')
- [OperationsSet2](#T-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet2 'Innofactor.Xrm.Utils.Common.Fluent.Access.OperationsSet2')
- [OperationsSet2](#T-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet2 'Innofactor.Xrm.Utils.Common.Fluent.Attribute.OperationsSet2')
- [OperationsSet2](#T-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet2 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet2')
  - [PrimaryIdAttribute](#P-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet2-PrimaryIdAttribute 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet2.PrimaryIdAttribute')
  - [PrimaryNameAttribute](#P-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet2-PrimaryNameAttribute 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet2.PrimaryNameAttribute')
  - [Assign()](#M-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet2-Assign 'Innofactor.Xrm.Utils.Common.Fluent.Access.OperationsSet2.Assign')
  - [Grant(accessMask)](#M-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet2-Grant-Microsoft-Crm-Sdk-Messages-AccessRights- 'Innofactor.Xrm.Utils.Common.Fluent.Access.OperationsSet2.Grant(Microsoft.Crm.Sdk.Messages.AccessRights)')
  - [Revoke()](#M-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet2-Revoke 'Innofactor.Xrm.Utils.Common.Fluent.Access.OperationsSet2.Revoke')
  - [Expand(columns)](#M-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet2-Expand-Microsoft-Xrm-Sdk-Query-ColumnSet- 'Innofactor.Xrm.Utils.Common.Fluent.Attribute.OperationsSet2.Expand(Microsoft.Xrm.Sdk.Query.ColumnSet)')
  - [Expand(columns)](#M-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet2-Expand-System-String[]- 'Innofactor.Xrm.Utils.Common.Fluent.Attribute.OperationsSet2.Expand(System.String[])')
  - [ToString()](#M-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet2-ToString 'Innofactor.Xrm.Utils.Common.Fluent.Attribute.OperationsSet2.ToString')
  - [GetPrimaryIdAttribute()](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet2-GetPrimaryIdAttribute 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet2.GetPrimaryIdAttribute')
  - [GetPrimaryNameAttribute()](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet2-GetPrimaryNameAttribute 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet2.GetPrimaryNameAttribute')
- [OperationsSet3](#T-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet3 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet3')
  - [Via(name)](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet3-Via-System-String- 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet3.Via(System.String)')
- [OperationsSet4](#T-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet4')
  - [Active(value)](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-Active-System-Boolean- 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet4.Active(System.Boolean)')
  - [Expand(columns)](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-Expand-Microsoft-Xrm-Sdk-Query-ColumnSet- 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet4.Expand(Microsoft.Xrm.Sdk.Query.ColumnSet)')
  - [Expand(columns)](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-Expand-System-String[]- 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet4.Expand(System.String[])')
  - [FilteredBy(condition)](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-FilteredBy-Microsoft-Xrm-Sdk-Query-FilterExpression- 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet4.FilteredBy(Microsoft.Xrm.Sdk.Query.FilterExpression)')
  - [Lock(value)](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-Lock-System-Boolean- 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet4.Lock(System.Boolean)')
  - [SortedBy(order)](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-SortedBy-Microsoft-Xrm-Sdk-Query-OrderExpression- 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet4.SortedBy(Microsoft.Xrm.Sdk.Query.OrderExpression)')
  - [SortedBy(attributeName,orderType)](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-SortedBy-System-String,Microsoft-Xrm-Sdk-Query-OrderType- 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet4.SortedBy(System.String,Microsoft.Xrm.Sdk.Query.OrderType)')
  - [SortedBy(order)](#M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-SortedBy-System-Collections-Generic-IEnumerable{Microsoft-Xrm-Sdk-Query-OrderExpression}- 'Innofactor.Xrm.Utils.Common.Fluent.Entity.OperationsSet4.SortedBy(System.Collections.Generic.IEnumerable{Microsoft.Xrm.Sdk.Query.OrderExpression})')
- [ParameterName](#T-Innofactor-Xrm-Utils-Common-Constants-ParameterName 'Innofactor.Xrm.Utils.Common.Constants.ParameterName')
- [PluginBase](#T-Innofactor-Xrm-Utils-Common-PluginBase 'Innofactor.Xrm.Utils.Common.PluginBase')
  - [#ctor()](#M-Innofactor-Xrm-Utils-Common-PluginBase-#ctor 'Innofactor.Xrm.Utils.Common.PluginBase.#ctor')
  - [Execute()](#M-Innofactor-Xrm-Utils-Common-PluginBase-Execute-System-IServiceProvider- 'Innofactor.Xrm.Utils.Common.PluginBase.Execute(System.IServiceProvider)')
  - [Execute(container)](#M-Innofactor-Xrm-Utils-Common-PluginBase-Execute-Innofactor-Xrm-Utils-Common-Interfaces-IPluginExecutionContainer- 'Innofactor.Xrm.Utils.Common.PluginBase.Execute(Innofactor.Xrm.Utils.Common.Interfaces.IPluginExecutionContainer)')
  - [Validate(context)](#M-Innofactor-Xrm-Utils-Common-PluginBase-Validate-Microsoft-Xrm-Sdk-IPluginExecutionContext- 'Innofactor.Xrm.Utils.Common.PluginBase.Validate(Microsoft.Xrm.Sdk.IPluginExecutionContext)')
- [PluginContainer](#T-Innofactor-Xrm-Utils-Common-PluginContainer 'Innofactor.Xrm.Utils.Common.PluginContainer')
  - [#ctor(provider)](#M-Innofactor-Xrm-Utils-Common-PluginContainer-#ctor-System-IServiceProvider- 'Innofactor.Xrm.Utils.Common.PluginContainer.#ctor(System.IServiceProvider)')
  - [Context](#P-Innofactor-Xrm-Utils-Common-PluginContainer-Context 'Innofactor.Xrm.Utils.Common.PluginContainer.Context')
  - [Logger](#P-Innofactor-Xrm-Utils-Common-PluginContainer-Logger 'Innofactor.Xrm.Utils.Common.PluginContainer.Logger')
  - [Service](#P-Innofactor-Xrm-Utils-Common-PluginContainer-Service 'Innofactor.Xrm.Utils.Common.PluginContainer.Service')
  - [Dispose()](#M-Innofactor-Xrm-Utils-Common-PluginContainer-Dispose 'Innofactor.Xrm.Utils.Common.PluginContainer.Dispose')
- [Query](#T-Innofactor-Xrm-Utils-Common-Misc-Query 'Innofactor.Xrm.Utils.Common.Misc.Query')
  - [AppendCondition(filt,type,attr,oper,val)](#M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendCondition-Microsoft-Xrm-Sdk-Query-FilterExpression,Microsoft-Xrm-Sdk-Query-LogicalOperator,System-String,Microsoft-Xrm-Sdk-Query-ConditionOperator,System-Object- 'Innofactor.Xrm.Utils.Common.Misc.Query.AppendCondition(Microsoft.Xrm.Sdk.Query.FilterExpression,Microsoft.Xrm.Sdk.Query.LogicalOperator,System.String,Microsoft.Xrm.Sdk.Query.ConditionOperator,System.Object)')
  - [AppendConditionActive(filt)](#M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendConditionActive-Microsoft-Xrm-Sdk-Query-FilterExpression- 'Innofactor.Xrm.Utils.Common.Misc.Query.AppendConditionActive(Microsoft.Xrm.Sdk.Query.FilterExpression)')
  - [AppendLink(linkentities,from,to,from_attr,to_attr)](#M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLink-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String,System-String,System-String- 'Innofactor.Xrm.Utils.Common.Misc.Query.AppendLink(Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity},System.String,System.String,System.String,System.String)')
  - [AppendLink1M(linkentities,from,to)](#M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLink1M-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String- 'Innofactor.Xrm.Utils.Common.Misc.Query.AppendLink1M(Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity},System.String,System.String)')
  - [AppendLinkM1(linkentities,from,to)](#M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLinkM1-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String- 'Innofactor.Xrm.Utils.Common.Misc.Query.AppendLinkM1(Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity},System.String,System.String)')
  - [AppendLinkMM(linkentities,from,to)](#M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLinkMM-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String- 'Innofactor.Xrm.Utils.Common.Misc.Query.AppendLinkMM(Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity},System.String,System.String)')
  - [AppendLinkMM(linkentities,intersect,from,to)](#M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLinkMM-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String,System-String- 'Innofactor.Xrm.Utils.Common.Misc.Query.AppendLinkMM(Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity},System.String,System.String,System.String)')
  - [AppendLinkMM(linkentities,intersect,from,from_attr,to,to_attr)](#M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLinkMM-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String,System-String,System-String,System-String- 'Innofactor.Xrm.Utils.Common.Misc.Query.AppendLinkMM(Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity},System.String,System.String,System.String,System.String,System.String)')
  - [GetFilterConditionByAttribute(filter,attribute)](#M-Innofactor-Xrm-Utils-Common-Misc-Query-GetFilterConditionByAttribute-Microsoft-Xrm-Sdk-Query-FilterExpression,System-String- 'Innofactor.Xrm.Utils.Common.Misc.Query.GetFilterConditionByAttribute(Microsoft.Xrm.Sdk.Query.FilterExpression,System.String)')
- [SortAttribute](#T-Innofactor-Xrm-Utils-Common-Misc-SortAttribute 'Innofactor.Xrm.Utils.Common.Misc.SortAttribute')
  - [#ctor(attribute,type)](#M-Innofactor-Xrm-Utils-Common-Misc-SortAttribute-#ctor-System-String,Microsoft-Xrm-Sdk-Query-OrderType- 'Innofactor.Xrm.Utils.Common.Misc.SortAttribute.#ctor(System.String,Microsoft.Xrm.Sdk.Query.OrderType)')
  - [Attribute](#F-Innofactor-Xrm-Utils-Common-Misc-SortAttribute-Attribute 'Innofactor.Xrm.Utils.Common.Misc.SortAttribute.Attribute')
  - [Type](#F-Innofactor-Xrm-Utils-Common-Misc-SortAttribute-Type 'Innofactor.Xrm.Utils.Common.Misc.SortAttribute.Type')

<a name='T-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions'></a>
## ContainerExtensions `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Extensions

##### Summary

Extension methods for IContainable classes

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Associate-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-Entity,System-String-'></a>
### Associate(container,entity,relatedentity,intersect) `method`

##### Summary

Associates current record with relatedentity, using specified intersect relationship

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') | Current entity |
| relatedentity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') | Related entity |
| intersect | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of the intersect relationship/entity |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ServiceModel.FaultException\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ServiceModel.FaultException`1 'System.ServiceModel.FaultException`1') | may be typed as:

[OrganizationServiceFault](#T-Microsoft-Xrm-Sdk-OrganizationServiceFault 'Microsoft.Xrm.Sdk.OrganizationServiceFault'): Thrown when association already exists. |

##### Remarks

To be used with N:N-relationships.

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Associate-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-EntityCollection,System-String-'></a>
### Associate(container,entity,relatedEntities,intersect) `method`

##### Summary

Associates current record with relatedentities, using specified intersect relationship

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| relatedEntities | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') | Collection of the entities to be related to current entity |
| intersect | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of the intersect relationship/entity |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ServiceModel.FaultException\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ServiceModel.FaultException`1 'System.ServiceModel.FaultException`1') | may be typed as:

[OrganizationServiceFault](#T-Microsoft-Xrm-Sdk-OrganizationServiceFault 'Microsoft.Xrm.Sdk.OrganizationServiceFault'): Thrown when any of the associations already exists. |

##### Remarks

To be used with N:N-relationships.

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Associate-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-EntityCollection,System-String,System-Int32-'></a>
### Associate(entity,container,relatedEntities,intersect,batchSize) `method`

##### Summary

Associates current record with relatedentities, using specified intersect relationship

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| container | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| relatedEntities | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') | Collection of the entities to be related to current entity |
| intersect | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of the intersect relationship/entity |
| batchSize | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Optional. Determines the max number of entities to associate per request |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ServiceModel.FaultException\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ServiceModel.FaultException`1 'System.ServiceModel.FaultException`1') | may be typed as:

[OrganizationServiceFault](#T-Microsoft-Xrm-Sdk-OrganizationServiceFault 'Microsoft.Xrm.Sdk.OrganizationServiceFault'): Thrown when any of the associations already exists. |

##### Remarks

To be used with N:N-relationships.

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Attribute-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String-'></a>
### Attribute(container,name) `method`

##### Summary

Initiates work with attributes

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Convert-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Query-QueryExpression-'></a>
### Convert(container,query) `method`

##### Summary

Converts QueryExpression to FetchXml

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| query | [Microsoft.Xrm.Sdk.Query.QueryExpression](#T-Microsoft-Xrm-Sdk-Query-QueryExpression 'Microsoft.Xrm.Sdk.Query.QueryExpression') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Create-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity-'></a>
### Create(container,entity) `method`

##### Summary



##### Returns

The Guid of the created entity.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Delete-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity-'></a>
### Delete(container,entity) `method`

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-EndSection-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer-'></a>
### EndSection() `method`

##### Summary

End section in the log file.

##### Parameters

This method has no parameters.

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Ensure-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,System-String-'></a>
### Ensure(container,entity,attribute) `method`

##### Summary

Checks if a property exists in the encapsulated Entity

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| attribute | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of property to check |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Entity-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity-'></a>
### Entity(container,target) `method`

##### Summary

Initiates work with entitites

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| target | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Entity-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-EntityReference-'></a>
### Entity(container,target) `method`

##### Summary

Initiates work with entitites

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| target | [Microsoft.Xrm.Sdk.EntityReference](#T-Microsoft-Xrm-Sdk-EntityReference 'Microsoft.Xrm.Sdk.EntityReference') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Entity-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String-'></a>
### Entity(container,logicalName) `method`

##### Summary

Initiates work with entitites

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| logicalName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Execute-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Messages-RetrieveEntityRequest-'></a>
### Execute(container,request) `method`

##### Summary

Method to be used when retrieving metadata, to be able to benefit from metadata caching abilities

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| request | [Microsoft.Xrm.Sdk.Messages.RetrieveEntityRequest](#T-Microsoft-Xrm-Sdk-Messages-RetrieveEntityRequest 'Microsoft.Xrm.Sdk.Messages.RetrieveEntityRequest') | Metadata request |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Execute-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Messages-RetrieveAttributeRequest-'></a>
### Execute(container,request) `method`

##### Summary

Method to be used when retrieving metadata, to be able to benefit from metadata caching abilities

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| request | [Microsoft.Xrm.Sdk.Messages.RetrieveAttributeRequest](#T-Microsoft-Xrm-Sdk-Messages-RetrieveAttributeRequest 'Microsoft.Xrm.Sdk.Messages.RetrieveAttributeRequest') | Metadata request |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Log-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String,System-Object[]-'></a>
### Log(message,args) `method`

##### Summary

Write message and parameter values to the log file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| args | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Merge-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-Entity-'></a>
### Merge(container,entity1,entity2) `method`

##### Summary



##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity1 | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| entity2 | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Principal-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity-'></a>
### Principal(container,principal) `method`

##### Summary

Initiates work with principals which is followed with access related opetations: Grant / Revoke / Assign

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| principal | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Principal-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-EntityReference-'></a>
### Principal(container,principal) `method`

##### Summary

Initiates work with principals which is followed with access related opetations: Grant / Revoke / Assign

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| principal | [Microsoft.Xrm.Sdk.EntityReference](#T-Microsoft-Xrm-Sdk-EntityReference 'Microsoft.Xrm.Sdk.EntityReference') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Reload-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity-'></a>
### Reload(container,entity) `method`

##### Summary

Reloads encapsulated Entity from database

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

##### Remarks

ToStringWithEntityName() is replaced with entity.LogicalName

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Reload-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,System-String[]-'></a>
### Reload(container,entity,columns) `method`

##### Summary

Reloads encapsulated Entity from database

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| columns | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | Set of colums with which entity should be reloaded |

##### Remarks

ToStringWithEntityName() is replaced with entity.LogicalName

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Reload-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-Query-ColumnSet-'></a>
### Reload(container,entity,columns) `method`

##### Summary

Reloads encapsulated Entity from database

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| columns | [Microsoft.Xrm.Sdk.Query.ColumnSet](#T-Microsoft-Xrm-Sdk-Query-ColumnSet 'Microsoft.Xrm.Sdk.Query.ColumnSet') | Set of colums with which entity should be reloaded |

##### Remarks

ToStringWithEntityName() is replaced with entity.LogicalName

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Retrieve-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-EntityReference,System-String[]-'></a>
### Retrieve(container,reference,columns) `method`

##### Summary

Encapsulated Retrieve method to be invoked on the service

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| reference | [Microsoft.Xrm.Sdk.EntityReference](#T-Microsoft-Xrm-Sdk-EntityReference 'Microsoft.Xrm.Sdk.EntityReference') |  |
| columns | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | Set of colums with which entity should be reloaded |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Retrieve-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-EntityReference,Microsoft-Xrm-Sdk-Query-ColumnSet-'></a>
### Retrieve(container,reference,columnSet) `method`

##### Summary

Encapsulated Retrieve method to be invoked on the service

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| reference | [Microsoft.Xrm.Sdk.EntityReference](#T-Microsoft-Xrm-Sdk-EntityReference 'Microsoft.Xrm.Sdk.EntityReference') |  |
| columnSet | [Microsoft.Xrm.Sdk.Query.ColumnSet](#T-Microsoft-Xrm-Sdk-Query-ColumnSet 'Microsoft.Xrm.Sdk.Query.ColumnSet') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Retrieve-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String,System-Guid,System-String[]-'></a>
### Retrieve(container,entityName,id,columns) `method`

##### Summary

Encapsulated Retrieve method to be invoked on the service

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entityName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| id | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |
| columns | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | Set of colums with which entity should be reloaded |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Retrieve-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String,System-Guid,Microsoft-Xrm-Sdk-Query-ColumnSet-'></a>
### Retrieve(container,entityName,id,columnSet) `method`

##### Summary

Encapsulated Retrieve method to be invoked on the service

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entityName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| id | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |
| columnSet | [Microsoft.Xrm.Sdk.Query.ColumnSet](#T-Microsoft-Xrm-Sdk-Query-ColumnSet 'Microsoft.Xrm.Sdk.Query.ColumnSet') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-RetrieveMultiple-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Query-QueryBase-'></a>
### RetrieveMultiple(container,query) `method`

##### Summary



##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| query | [Microsoft.Xrm.Sdk.Query.QueryBase](#T-Microsoft-Xrm-Sdk-Query-QueryBase 'Microsoft.Xrm.Sdk.Query.QueryBase') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-RetrieveMultiple-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String,System-String[],System-Object[],Microsoft-Xrm-Sdk-Query-ColumnSet-'></a>
### RetrieveMultiple(container,entity,attribute,value,columns) `method`

##### Summary

Retrieve objects matching given criteria

##### Returns

EntityCollection that encapsulate the resulting Entity records

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Entity's logical name |
| attribute | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |
| value | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') |  |
| columns | [Microsoft.Xrm.Sdk.Query.ColumnSet](#T-Microsoft-Xrm-Sdk-Query-ColumnSet 'Microsoft.Xrm.Sdk.Query.ColumnSet') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Save-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity-'></a>
### Save(container,entity) `method`

##### Summary

Save the entity record. If it has a valid Id it will be updated, otherwise new record created.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-SetState-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity,System-Int32,System-Int32-'></a>
### SetState(container,entity,state,status) `method`

##### Summary

Update state and status of current record

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| state | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Active=0 and Inactive=1 |
| status | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Active=1 and Inactive=2 |

##### Remarks

http://msdynamicscrmblog.wordpress.com/2013/10/26/status-and-status-reason-values-in-dynamics-crm-2013/comment-page-1/
ToStringWithEntityName() is replaced with entity.LogicalName

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-StartSection-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,System-String-'></a>
### StartSection(name) `method`

##### Summary

Starts a section in the log file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContainerExtensions-Update-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer,Microsoft-Xrm-Sdk-Entity-'></a>
### Update(container,entity) `method`

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IExecutionContainer') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='T-Innofactor-Xrm-Utils-Common-Extensions-ContextExtensions'></a>
## ContextExtensions `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Extensions

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContextExtensions-GetEntityId-Microsoft-Xrm-Sdk-IPluginExecutionContext-'></a>
### GetEntityId(context) `method`

##### Summary

Retrieves EntityId from the Context
Create, Update, Delete, SetState, Assign, DeliverIncoming

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| context | [Microsoft.Xrm.Sdk.IPluginExecutionContext](#T-Microsoft-Xrm-Sdk-IPluginExecutionContext 'Microsoft.Xrm.Sdk.IPluginExecutionContext') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-ContextExtensions-IsChangedAnyOf-Microsoft-Xrm-Sdk-IPluginExecutionContext,System-String[]-'></a>
### IsChangedAnyOf(context,attributes) `method`

##### Summary

Returnerar true om något attribut i listan återfinns i Target i Context.
Om det är ett Create-message så returneras alltid true
Om Target saknas så returneras alltid true

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| context | [Microsoft.Xrm.Sdk.IPluginExecutionContext](#T-Microsoft-Xrm-Sdk-IPluginExecutionContext 'Microsoft.Xrm.Sdk.IPluginExecutionContext') |  |
| attributes | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='T-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions'></a>
## EntityCollectionExtensions `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Extensions

##### Summary

Extension methods for EntityCollection class

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Add-Microsoft-Xrm-Sdk-EntityCollection,Microsoft-Xrm-Sdk-Entity-'></a>
### Add(collection,entity) `method`

##### Summary

Adds entity to current collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') |  |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-AddRange-Microsoft-Xrm-Sdk-EntityCollection,Microsoft-Xrm-Sdk-EntityCollection-'></a>
### AddRange(collection,entities) `method`

##### Summary

Adds range of entities to current collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') |  |
| entities | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Contains-Microsoft-Xrm-Sdk-EntityCollection,Microsoft-Xrm-Sdk-Entity-'></a>
### Contains(collection,item) `method`

##### Summary

Checks if specified item is available in the collection. Comparison is strictly by Id.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') |  |
| item | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Contains-Microsoft-Xrm-Sdk-EntityCollection,System-Guid-'></a>
### Contains(collection,id) `method`

##### Summary

Checks if a record with specified id is available in the collection.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') |  |
| id | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Count-Microsoft-Xrm-Sdk-EntityCollection-'></a>
### Count(collection) `method`

##### Summary

Counts number of record in current collection

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Get-Microsoft-Xrm-Sdk-EntityCollection,System-Guid-'></a>
### Get(collection,id) `method`

##### Summary

Returns record with specified id if it's available in the collection.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') |  |
| id | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-Sort-Microsoft-Xrm-Sdk-EntityCollection,System-String[]-'></a>
### Sort(collection,attributes) `method`

##### Summary

Sort the collection based on given attribute names

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') |  |
| attributes | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | Array of attribute names to sort by. Prepend attribute name with ! to sort DESC. |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityCollectionExtensions-ToEntityReferenceCollection-Microsoft-Xrm-Sdk-EntityCollection-'></a>
### ToEntityReferenceCollection(collection) `method`

##### Summary

Turns collection of [Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') into collection of [EntityReference](#T-Microsoft-Xrm-Sdk-EntityReference 'Microsoft.Xrm.Sdk.EntityReference')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [Microsoft.Xrm.Sdk.EntityCollection](#T-Microsoft-Xrm-Sdk-EntityCollection 'Microsoft.Xrm.Sdk.EntityCollection') |  |

<a name='T-Innofactor-Xrm-Utils-Common-Misc-EntityComparer'></a>
## EntityComparer `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Misc

##### Summary

A class used to compare cintdynentity instances

<a name='M-Innofactor-Xrm-Utils-Common-Misc-EntityComparer-#ctor-System-String[]-'></a>
### #ctor(attributes) `constructor`

##### Summary

Constructor of CintDynEntity class. Takes a list of attribute names as an argument.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| attributes | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The attributes to sort the comparison by...... |

<a name='P-Innofactor-Xrm-Utils-Common-Misc-EntityComparer-SortAttributes'></a>
### SortAttributes `property`

##### Summary

Property returning the configured sort attributes.

##### Returns

The list of sort attributes

<a name='M-Innofactor-Xrm-Utils-Common-Misc-EntityComparer-Compare-Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-Entity-'></a>
### Compare(x,y) `method`

##### Summary

The method that performs the actual comparison in the CintDynEntityComparer class.

##### Returns

An integer which is greater than 0 if the x parameter is greater than the y parameter, 0 if they are equal, and negative if x is less than y.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| x | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') | The Entity to compare. |
| y | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') | The Entity to compare with. |

<a name='T-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions'></a>
## EntityExtensions `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Extensions

##### Summary

Light-weight features inspired by CintDynEntity

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-CloneAttributes-Microsoft-Xrm-Sdk-Entity-'></a>
### CloneAttributes(entity) `method`

##### Summary

Clones entity instance to a new C# instance

##### Returns

Cloned entity

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

##### Remarks

Does NOT create a copy in database, just a new copy to work with in code.

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-CloneId-Microsoft-Xrm-Sdk-Entity-'></a>
### CloneId(entity) `method`

##### Summary

Clones entity instance to a new C# instance

##### Returns

Cloned entity

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

##### Remarks

Does NOT create a copy in database, just a new copy to work with in code.

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-Contains-Microsoft-Xrm-Sdk-Entity,System-String,System-Boolean-'></a>
### Contains(entity,name,notnull) `method`

##### Summary



##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| notnull | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-GetAttribute``1-Microsoft-Xrm-Sdk-Entity,System-String,``0-'></a>
### GetAttribute\`\`1(entity,attribute,default) `method`

##### Summary

Generic method to retrieve property with name "name" of type "T"

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| attribute | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| default | [\`\`0](#T-``0 '``0') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-IsActive-Microsoft-Xrm-Sdk-Entity,System-Boolean-'></a>
### IsActive(entity,default) `method`

##### Summary

Gets bool indicating if record is active (writable) or inactive.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| default | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Default value if statecode is missing in entity. |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-IsActive-Microsoft-Xrm-Sdk-Entity-'></a>
### IsActive(entity) `method`

##### Summary

Returns true if entity has an active state. If statecode is not available in the attribute collection an exception is thrown.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-Merge-Microsoft-Xrm-Sdk-Entity,Microsoft-Xrm-Sdk-Entity-'></a>
### Merge(container,entity1,entity2) `method`

##### Summary



##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| entity1 | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-PropertyLinkedEntity``1-Microsoft-Xrm-Sdk-Entity,System-String,System-String,``0-'></a>
### PropertyLinkedEntity\`\`1(entity,linkedEntityAlias,name,default) `method`

##### Summary

Om entiteten innehåller attribut från länkade entiteter efter läsning så måste aliaset för den länkade entiteten anges.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| linkedEntityAlias | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| default | [\`\`0](#T-``0 '``0') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-RemoveProperty-Microsoft-Xrm-Sdk-Entity,System-String-'></a>
### RemoveProperty(entity,name) `method`

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-SetAttribute``1-Microsoft-Xrm-Sdk-Entity,System-String,``0-'></a>
### SetAttribute\`\`1(entity,name,value) `method`

##### Summary

Generic method to add property with "name" and set its value of type "T" to "value"

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| value | [\`\`0](#T-``0 '``0') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Innofactor-Xrm-Utils-Common-Extensions-EntityExtensions-SetOwner-Microsoft-Xrm-Sdk-Entity,System-Guid-'></a>
### SetOwner(entity,user) `method`

##### Summary

Sätter current user (from context) som owner på entity

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entity | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |
| user | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='T-Innofactor-Xrm-Utils-Common-Misc-EntitySet'></a>
## EntitySet `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Misc

<a name='P-Innofactor-Xrm-Utils-Common-Misc-EntitySet-Complete'></a>
### Complete `property`

##### Summary

All available entity information from context

##### Returns

Complete [Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity'), merge of all atributes found on \`target\`,
\`preimage\` and \`postimage\` entiies

<a name='P-Innofactor-Xrm-Utils-Common-Misc-EntitySet-Post'></a>
### Post `property`

##### Summary

Post image information from plugin execution context. The image name is hardcoded as \`postimage\`

##### Returns

Post [Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity')

<a name='P-Innofactor-Xrm-Utils-Common-Misc-EntitySet-Pre'></a>
### Pre `property`

##### Summary

Pre image information from plugin execution context. The image name is hardcoded as \`preimage\`

##### Returns

Pre [Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity')

<a name='P-Innofactor-Xrm-Utils-Common-Misc-EntitySet-Target'></a>
### Target `property`

##### Summary

Gets target information from plugin execution context

##### Returns

Target [Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity')

<a name='M-Innofactor-Xrm-Utils-Common-Misc-EntitySet-GetCompleteEntity-Microsoft-Xrm-Sdk-IPluginExecutionContext-'></a>
### GetCompleteEntity() `method`

##### Summary



##### Returns



##### Parameters

This method has no parameters.

<a name='T-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer'></a>
## IExecutionContainer `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Interfaces

##### Summary

Core object that helps to keep all objects and methods needed for CRM development in
package easy to access and operate

<a name='P-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer-Logger'></a>
### Logger `property`

##### Summary

Get instance of the [ITracingService](#T-Microsoft-Xrm-Sdk-ITracingService 'Microsoft.Xrm.Sdk.ITracingService') assosiated with current container

<a name='P-Innofactor-Xrm-Utils-Common-Interfaces-IExecutionContainer-Service'></a>
### Service `property`

##### Summary

Gets instance of [IOrganizationService](#T-Microsoft-Xrm-Sdk-IOrganizationService 'Microsoft.Xrm.Sdk.IOrganizationService') assosiated with current container

<a name='T-Innofactor-Xrm-Utils-Common-Interfaces-IPluginExecutionContainer'></a>
## IPluginExecutionContainer `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Interfaces

##### Summary

Plugin specific extensions to IContainable

<a name='P-Innofactor-Xrm-Utils-Common-Interfaces-IPluginExecutionContainer-Context'></a>
### Context `property`

##### Summary

Gets instance of the [IPluginExecutionContext](#T-Microsoft-Xrm-Sdk-IPluginExecutionContext 'Microsoft.Xrm.Sdk.IPluginExecutionContext') assosiated with current container

<a name='P-Innofactor-Xrm-Utils-Common-Interfaces-IPluginExecutionContainer-Provider'></a>
### Provider `property`

##### Summary

Gets instance of initial [IServiceProvider](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IServiceProvider 'System.IServiceProvider') assosiated with current plugin instance.

<a name='T-Innofactor-Xrm-Utils-Common-Constants-MessageName'></a>
## MessageName `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Constants

##### Summary

Message names for plugin steps

<a name='T-Innofactor-Xrm-Utils-Common-Constants-MessageProcessingStage'></a>
## MessageProcessingStage `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Constants

##### Summary

Message processing stages for plugin steps

<a name='T-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet1'></a>
## OperationsSet1 `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Fluent.Access

<a name='T-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet1'></a>
## OperationsSet1 `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Fluent.Attribute

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet1-On-Microsoft-Xrm-Sdk-Entity-'></a>
### On(target) `method`

##### Summary

Adds information about entity to work with

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| target | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet1-On-Microsoft-Xrm-Sdk-EntityReference-'></a>
### On(target) `method`

##### Summary

Adds information about entity to work with

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| target | [Microsoft.Xrm.Sdk.EntityReference](#T-Microsoft-Xrm-Sdk-EntityReference 'Microsoft.Xrm.Sdk.EntityReference') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet1-On-Microsoft-Xrm-Sdk-Entity-'></a>
### On(target) `method`

##### Summary

Adds information about entity to work with

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| target | [Microsoft.Xrm.Sdk.Entity](#T-Microsoft-Xrm-Sdk-Entity 'Microsoft.Xrm.Sdk.Entity') |  |

<a name='T-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet2'></a>
## OperationsSet2 `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Fluent.Access

<a name='T-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet2'></a>
## OperationsSet2 `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Fluent.Attribute

<a name='T-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet2'></a>
## OperationsSet2 `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Fluent.Entity

<a name='P-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet2-PrimaryIdAttribute'></a>
### PrimaryIdAttribute `property`

##### Summary

Primary Id attribute of the entity

<a name='P-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet2-PrimaryNameAttribute'></a>
### PrimaryNameAttribute `property`

##### Summary

Primary Name attribute of the entity

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet2-Assign'></a>
### Assign() `method`

##### Summary

Assigns current record to given principal

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet2-Grant-Microsoft-Crm-Sdk-Messages-AccessRights-'></a>
### Grant(accessMask) `method`

##### Summary

Grants access to current record to given principal

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| accessMask | [Microsoft.Crm.Sdk.Messages.AccessRights](#T-Microsoft-Crm-Sdk-Messages-AccessRights 'Microsoft.Crm.Sdk.Messages.AccessRights') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Access-OperationsSet2-Revoke'></a>
### Revoke() `method`

##### Summary

Revokes access from current record from given principal

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet2-Expand-Microsoft-Xrm-Sdk-Query-ColumnSet-'></a>
### Expand(columns) `method`

##### Summary

Will add given `columns` to the operation

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| columns | [Microsoft.Xrm.Sdk.Query.ColumnSet](#T-Microsoft-Xrm-Sdk-Query-ColumnSet 'Microsoft.Xrm.Sdk.Query.ColumnSet') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet2-Expand-System-String[]-'></a>
### Expand(columns) `method`

##### Summary

Will add given `columns` to the operation

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| columns | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Attribute-OperationsSet2-ToString'></a>
### ToString() `method`

##### Summary

Gets a readable string representation of given attribute

##### Returns

Formatted value of the attribute

##### Parameters

This method has no parameters.

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet2-GetPrimaryIdAttribute'></a>
### GetPrimaryIdAttribute() `method`

##### Summary

Get the primary id attribute of the target entity

##### Returns



##### Parameters

This method has no parameters.

##### Remarks

Metadata request that is time consuming, but results are cached.

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet2-GetPrimaryNameAttribute'></a>
### GetPrimaryNameAttribute() `method`

##### Summary

Gets primary name attribute of the entity

##### Returns



##### Parameters

This method has no parameters.

<a name='T-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet3'></a>
## OperationsSet3 `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Fluent.Entity

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet3-Via-System-String-'></a>
### Via(name) `method`

##### Summary

Sets `name` of the attribute or relation via which association was perfomed

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of the attribute or relation |

<a name='T-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4'></a>
## OperationsSet4 `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Fluent.Entity

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-Active-System-Boolean-'></a>
### Active(value) `method`

##### Summary

Add locking flag explicitly

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-Expand-Microsoft-Xrm-Sdk-Query-ColumnSet-'></a>
### Expand(columns) `method`

##### Summary

Retrieves records (children) relating to current record (parent)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| columns | [Microsoft.Xrm.Sdk.Query.ColumnSet](#T-Microsoft-Xrm-Sdk-Query-ColumnSet 'Microsoft.Xrm.Sdk.Query.ColumnSet') | [ColumnSet](#T-Microsoft-Xrm-Sdk-Query-ColumnSet 'Microsoft.Xrm.Sdk.Query.ColumnSet') to expand |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-Expand-System-String[]-'></a>
### Expand(columns) `method`

##### Summary

Will add given `columns` to the operation

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| columns | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-FilteredBy-Microsoft-Xrm-Sdk-Query-FilterExpression-'></a>
### FilteredBy(condition) `method`

##### Summary

Add fintering condition to composed query

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| condition | [Microsoft.Xrm.Sdk.Query.FilterExpression](#T-Microsoft-Xrm-Sdk-Query-FilterExpression 'Microsoft.Xrm.Sdk.Query.FilterExpression') | [FilterExpression](#T-Microsoft-Xrm-Sdk-Query-FilterExpression 'Microsoft.Xrm.Sdk.Query.FilterExpression') to apply |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-Lock-System-Boolean-'></a>
### Lock(value) `method`

##### Summary

Add locking flag explicitly

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-SortedBy-Microsoft-Xrm-Sdk-Query-OrderExpression-'></a>
### SortedBy(order) `method`

##### Summary

Add sorting order to composed query

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| order | [Microsoft.Xrm.Sdk.Query.OrderExpression](#T-Microsoft-Xrm-Sdk-Query-OrderExpression 'Microsoft.Xrm.Sdk.Query.OrderExpression') | [OrderExpression](#T-Microsoft-Xrm-Sdk-Query-OrderExpression 'Microsoft.Xrm.Sdk.Query.OrderExpression') to apply |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-SortedBy-System-String,Microsoft-Xrm-Sdk-Query-OrderType-'></a>
### SortedBy(attributeName,orderType) `method`

##### Summary

Add sorting order to composed query

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| attributeName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| orderType | [Microsoft.Xrm.Sdk.Query.OrderType](#T-Microsoft-Xrm-Sdk-Query-OrderType 'Microsoft.Xrm.Sdk.Query.OrderType') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Fluent-Entity-OperationsSet4-SortedBy-System-Collections-Generic-IEnumerable{Microsoft-Xrm-Sdk-Query-OrderExpression}-'></a>
### SortedBy(order) `method`

##### Summary

Add sorting order to composed query

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| order | [System.Collections.Generic.IEnumerable{Microsoft.Xrm.Sdk.Query.OrderExpression}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{Microsoft.Xrm.Sdk.Query.OrderExpression}') | Collection of [OrderExpression](#T-Microsoft-Xrm-Sdk-Query-OrderExpression 'Microsoft.Xrm.Sdk.Query.OrderExpression') to apply |

<a name='T-Innofactor-Xrm-Utils-Common-Constants-ParameterName'></a>
## ParameterName `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Constants

##### Summary

Common parameter names for InputParameters and OutputParameters in plugin steps

<a name='T-Innofactor-Xrm-Utils-Common-PluginBase'></a>
## PluginBase `type`

##### Namespace

Innofactor.Xrm.Utils.Common

##### Summary

MS CRM Base Plugin. Makes usage of [PluginContainer](#T-Innofactor-Xrm-Utils-Common-PluginContainer 'Innofactor.Xrm.Utils.Common.PluginContainer') more easy.

<a name='M-Innofactor-Xrm-Utils-Common-PluginBase-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new instance of the [PluginBase](#T-Innofactor-Xrm-Utils-Common-PluginBase 'Innofactor.Xrm.Utils.Common.PluginBase') class. Will use refrected name of the calling plugin.

##### Parameters

This constructor has no parameters.

<a name='M-Innofactor-Xrm-Utils-Common-PluginBase-Execute-System-IServiceProvider-'></a>
### Execute() `method`

##### Summary

Default entry point for CRM plugin. Validater will be executed. In case of success, log will
be initialized and main code will be invoked

##### Parameters

This method has no parameters.

<a name='M-Innofactor-Xrm-Utils-Common-PluginBase-Execute-Innofactor-Xrm-Utils-Common-Interfaces-IPluginExecutionContainer-'></a>
### Execute(container) `method`

##### Summary

Main entry point for the plugin

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| container | [Innofactor.Xrm.Utils.Common.Interfaces.IPluginExecutionContainer](#T-Innofactor-Xrm-Utils-Common-Interfaces-IPluginExecutionContainer 'Innofactor.Xrm.Utils.Common.Interfaces.IPluginExecutionContainer') |  |

<a name='M-Innofactor-Xrm-Utils-Common-PluginBase-Validate-Microsoft-Xrm-Sdk-IPluginExecutionContext-'></a>
### Validate(context) `method`

##### Summary

Method to validate plugin's execution context

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| context | [Microsoft.Xrm.Sdk.IPluginExecutionContext](#T-Microsoft-Xrm-Sdk-IPluginExecutionContext 'Microsoft.Xrm.Sdk.IPluginExecutionContext') |  |

<a name='T-Innofactor-Xrm-Utils-Common-PluginContainer'></a>
## PluginContainer `type`

##### Namespace

Innofactor.Xrm.Utils.Common

##### Summary

Container object that helps to keep all objects and methods needed for CRM development in
package easy to access and operate

<a name='M-Innofactor-Xrm-Utils-Common-PluginContainer-#ctor-System-IServiceProvider-'></a>
### #ctor(provider) `constructor`

##### Summary

Initializes a new instance of the [PluginContainer](#T-Innofactor-Xrm-Utils-Common-PluginContainer 'Innofactor.Xrm.Utils.Common.PluginContainer') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| provider | [System.IServiceProvider](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IServiceProvider 'System.IServiceProvider') | Instance of [IServiceProvider](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IServiceProvider 'System.IServiceProvider') taken from MS CRM server |

<a name='P-Innofactor-Xrm-Utils-Common-PluginContainer-Context'></a>
### Context `property`

##### Summary

Gets instance of the [IPluginExecutionContext](#T-Microsoft-Xrm-Sdk-IPluginExecutionContext 'Microsoft.Xrm.Sdk.IPluginExecutionContext') assosiated with current container

<a name='P-Innofactor-Xrm-Utils-Common-PluginContainer-Logger'></a>
### Logger `property`

##### Summary

Get instance of the [](#!-ILoggable 'ILoggable') assosiated with current container

<a name='P-Innofactor-Xrm-Utils-Common-PluginContainer-Service'></a>
### Service `property`

##### Summary

Gets instance of [](#!-IServicable 'IServicable') assosiated with current container

<a name='M-Innofactor-Xrm-Utils-Common-PluginContainer-Dispose'></a>
### Dispose() `method`

##### Summary



##### Parameters

This method has no parameters.

<a name='T-Innofactor-Xrm-Utils-Common-Misc-Query'></a>
## Query `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Misc

##### Summary

Various utils for retrieving and updating entities and attributes

<a name='M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendCondition-Microsoft-Xrm-Sdk-Query-FilterExpression,Microsoft-Xrm-Sdk-Query-LogicalOperator,System-String,Microsoft-Xrm-Sdk-Query-ConditionOperator,System-Object-'></a>
### AppendCondition(filt,type,attr,oper,val) `method`

##### Summary

Appends QueryExpression Condition to the FilterExpression

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filt | [Microsoft.Xrm.Sdk.Query.FilterExpression](#T-Microsoft-Xrm-Sdk-Query-FilterExpression 'Microsoft.Xrm.Sdk.Query.FilterExpression') | FilterExpression to add condition to |
| type | [Microsoft.Xrm.Sdk.Query.LogicalOperator](#T-Microsoft-Xrm-Sdk-Query-LogicalOperator 'Microsoft.Xrm.Sdk.Query.LogicalOperator') | Operator for FilterExpression |
| attr | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Attribut to apply condition to |
| oper | [Microsoft.Xrm.Sdk.Query.ConditionOperator](#T-Microsoft-Xrm-Sdk-Query-ConditionOperator 'Microsoft.Xrm.Sdk.Query.ConditionOperator') | Operator for condition |
| val | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | Value to apply operation on |

<a name='M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendConditionActive-Microsoft-Xrm-Sdk-Query-FilterExpression-'></a>
### AppendConditionActive(filt) `method`

##### Summary

Appends QueryExpression Condition to verify StateCode=Active

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filt | [Microsoft.Xrm.Sdk.Query.FilterExpression](#T-Microsoft-Xrm-Sdk-Query-FilterExpression 'Microsoft.Xrm.Sdk.Query.FilterExpression') | FilterExpression to add condition to |

<a name='M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLink-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String,System-String,System-String-'></a>
### AppendLink(linkentities,from,to,from_attr,to_attr) `method`

##### Summary

Appends QueryExpression linked entity to the LinkEntities list

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| linkentities | [Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}](#T-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity} 'Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}') | LinkEntities collection to add linked entity to |
| from | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Link From entity |
| to | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Link To entity |
| from_attr | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Attribute name on From entity |
| to_attr | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Attribute name on To entity |

<a name='M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLink1M-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String-'></a>
### AppendLink1M(linkentities,from,to) `method`

##### Summary

Use to generate link between 1:M entities (for standard identifying field names)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| linkentities | [Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}](#T-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity} 'Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}') |  |
| from | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| to | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLinkM1-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String-'></a>
### AppendLinkM1(linkentities,from,to) `method`

##### Summary

Use to generate link between M:1 entities (for standard identifying field names)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| linkentities | [Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}](#T-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity} 'Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}') |  |
| from | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| to | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLinkMM-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String-'></a>
### AppendLinkMM(linkentities,from,to) `method`

##### Summary

Use to generate link between N:N entities (for standard identifying field names and intersect table name)

##### Returns

LinkEntity for the To entity

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| linkentities | [Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}](#T-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity} 'Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}') |  |
| from | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| to | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLinkMM-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String,System-String-'></a>
### AppendLinkMM(linkentities,intersect,from,to) `method`

##### Summary

Use to generate link between N:N entities (for standard identifying field names but non-standard intersect table name)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| linkentities | [Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}](#T-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity} 'Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}') |  |
| intersect | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| from | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| to | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Misc-Query-AppendLinkMM-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity},System-String,System-String,System-String,System-String,System-String-'></a>
### AppendLinkMM(linkentities,intersect,from,from_attr,to,to_attr) `method`

##### Summary

Use to generate link between N:N entities (for non-standard identifying field names and intersect table name)

##### Returns

LinkEntity for the To entity

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| linkentities | [Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}](#T-Microsoft-Xrm-Sdk-DataCollection{Microsoft-Xrm-Sdk-Query-LinkEntity} 'Microsoft.Xrm.Sdk.DataCollection{Microsoft.Xrm.Sdk.Query.LinkEntity}') |  |
| intersect | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| from | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| from_attr | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| to | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| to_attr | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Innofactor-Xrm-Utils-Common-Misc-Query-GetFilterConditionByAttribute-Microsoft-Xrm-Sdk-Query-FilterExpression,System-String-'></a>
### GetFilterConditionByAttribute(filter,attribute) `method`

##### Summary

Gets first found condition for attribute with given name

##### Returns

First found `ConditionExpression`, or null if no condition is found

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | [Microsoft.Xrm.Sdk.Query.FilterExpression](#T-Microsoft-Xrm-Sdk-Query-FilterExpression 'Microsoft.Xrm.Sdk.Query.FilterExpression') | FilterExpression in which to look for condition, typically `myQuery.Criteria` |
| attribute | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of attribute on condition to return |

##### Remarks

Iterated conditions on the filter itself, and any sub filter collections.

<a name='T-Innofactor-Xrm-Utils-Common-Misc-SortAttribute'></a>
## SortAttribute `type`

##### Namespace

Innofactor.Xrm.Utils.Common.Misc

##### Summary

A class used to contain the sorting attributes for the comparer class.

<a name='M-Innofactor-Xrm-Utils-Common-Misc-SortAttribute-#ctor-System-String,Microsoft-Xrm-Sdk-Query-OrderType-'></a>
### #ctor(attribute,type) `constructor`

##### Summary

Constructor of SortAttribute class. Takes an attribute name and an OrderType as arguments.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| attribute | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The sort attribute |
| type | [Microsoft.Xrm.Sdk.Query.OrderType](#T-Microsoft-Xrm-Sdk-Query-OrderType 'Microsoft.Xrm.Sdk.Query.OrderType') | The sort attribute sorting type (OrderType) |

<a name='F-Innofactor-Xrm-Utils-Common-Misc-SortAttribute-Attribute'></a>
### Attribute `constants`

##### Summary

Property returning the sort attribute.

##### Returns

The string that is the sort attribute.

<a name='F-Innofactor-Xrm-Utils-Common-Misc-SortAttribute-Type'></a>
### Type `constants`

##### Summary

Property returning the sorting type.

##### Returns

The OrderType value.