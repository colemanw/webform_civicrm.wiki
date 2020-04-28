karins-MBP:roundearth.local sysadmin$ drupal-check web/modules/contrib/webform_civicrm
 26/26 [▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] 100%

 ------ --------------------------------------------------- 
  Line   includes/contact_component.inc                     
 ------ --------------------------------------------------- 
  21     Call to deprecated function node_load().           
  23     Call to deprecated function drupal_set_message().  
  322    Call to deprecated function node_load().           
  598    Call to deprecated function drupal_set_message().  
 ------ --------------------------------------------------- 

 ------ -------------------------------------------------------------------------------------------------------------------------- 
  Line   includes/wf_crm_admin_component.inc                                                                                       
 ------ -------------------------------------------------------------------------------------------------------------------------- 
         Class wf_crm_admin_component was not found while trying to analyse it - autoloading is probably not configured properly.  
 ------ -------------------------------------------------------------------------------------------------------------------------- 

 ------ --------------------------------------------------------------------------------------------------------------------- 
  Line   includes/wf_crm_admin_form.inc                                                                                       
 ------ --------------------------------------------------------------------------------------------------------------------- 
         Class wf_crm_admin_form was not found while trying to analyse it - autoloading is probably not configured properly.  
 ------ --------------------------------------------------------------------------------------------------------------------- 

 ------ --------------------------------------------------------------------------------------------------------------------- 
  Line   includes/wf_crm_admin_help.inc                                                                                       
 ------ --------------------------------------------------------------------------------------------------------------------- 
         Class wf_crm_admin_help was not found while trying to analyse it - autoloading is probably not configured properly.  
 ------ --------------------------------------------------------------------------------------------------------------------- 

 ------ ----------------------------------------------------------------------------------------------------------------------- 
  Line   includes/wf_crm_webform_ajax.inc                                                                                       
 ------ ----------------------------------------------------------------------------------------------------------------------- 
         Class wf_crm_webform_ajax was not found while trying to analyse it - autoloading is probably not configured properly.  
 ------ ----------------------------------------------------------------------------------------------------------------------- 

 ------ ----------------------------------------------------------------------------------------------------------------------- 
  Line   includes/wf_crm_webform_base.inc                                                                                       
 ------ ----------------------------------------------------------------------------------------------------------------------- 
         Class wf_crm_webform_base was not found while trying to analyse it - autoloading is probably not configured properly.  
 ------ ----------------------------------------------------------------------------------------------------------------------- 

 ------ ------------------------------------------------------------------------------------------------------------------------------ 
  Line   includes/wf_crm_webform_postprocess.inc                                                                                       
 ------ ------------------------------------------------------------------------------------------------------------------------------ 
         Class wf_crm_webform_postprocess was not found while trying to analyse it - autoloading is probably not configured properly.  
 ------ ------------------------------------------------------------------------------------------------------------------------------ 

 ------ ----------------------------------------------------------------------------------------------------------------------------- 
  Line   includes/wf_crm_webform_preprocess.inc                                                                                       
 ------ ----------------------------------------------------------------------------------------------------------------------------- 
         Class wf_crm_webform_preprocess was not found while trying to analyse it - autoloading is probably not configured properly.  
 ------ ----------------------------------------------------------------------------------------------------------------------------- 

 ------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------ 
  Line   src/Controller/AjaxController.php                                                                                                                                 
 ------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------ 
  14     Drupal\Core\DependencyInjection\ContainerNotInitializedException (\Drupal::$container is not initialized yet. \Drupal::setContainer() must be called with a real  
         container.) thrown while autoloading class Drupal\webform_civicrm\Controller\AjaxController.                                                                      
 ------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------ 

 ------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------ 
  Line   src/Plugin/WebformHandler/CivicrmWebformHandler.php                                                                                                               
 ------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------ 
  36     Drupal\Core\DependencyInjection\ContainerNotInitializedException (\Drupal::$container is not initialized yet. \Drupal::setContainer() must be called with a real  
         container.) thrown while autoloading class Drupal\webform_civicrm\Plugin\WebformHandler\CivicrmWebformHandler.                                                    
 ------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------ 

 ------ --------------------------------------------------------------------------------------- 
  Line   tests/src/Kernel/FieldOptionsTest.php                                                  
 ------ --------------------------------------------------------------------------------------- 
         Internal error: Class 'Drupal\TestTools\PhpUnitCompatibility\RunnerVersion' not found  
         Run PHPStan with --debug option and post the stack trace to:                           
         https://github.com/phpstan/phpstan/issues/new                                          
 ------ --------------------------------------------------------------------------------------- 

 ------ --------------------------------------------------------------------------------------- 
  Line   tests/src/Unit/UtilsTest.php                                                           
 ------ --------------------------------------------------------------------------------------- 
         Internal error: Class 'Drupal\TestTools\PhpUnitCompatibility\RunnerVersion' not found  
         Run PHPStan with --debug option and post the stack trace to:                           
         https://github.com/phpstan/phpstan/issues/new                                          
 ------ --------------------------------------------------------------------------------------- 

 ------ --------------------------------------------------- 
  Line   webform_civicrm.install                            
 ------ --------------------------------------------------- 
  157    Call to deprecated function db_add_field().        
  165    Call to deprecated function db_query().            
  196    Call to deprecated function db_add_field().        
  209    Call to deprecated function db_add_field().        
  217    Call to deprecated function db_add_field().        
  227    Call to deprecated function db_change_field().     
  229    Call to deprecated function db_update().           
  247    Call to deprecated function db_query().            
  266    Call to deprecated function db_update().           
  273    Call to deprecated function db_query().            
  297    Call to deprecated function db_update().           
  303    Call to deprecated function db_drop_field().       
  304    Call to deprecated function db_drop_field().       
  319    Call to deprecated function db_add_field().        
  333    Call to deprecated function db_add_field().        
  343    Call to deprecated function db_query().            
  350    Call to deprecated function db_query().            
  372    Call to deprecated function db_query().            
  375    Call to deprecated function db_query().            
  389    Call to deprecated function db_query().            
  413    Call to deprecated function db_query().            
  428    Call to deprecated function db_query().            
  429    Call to deprecated function db_query().            
  448    Call to deprecated function node_load().           
  492    Call to deprecated function db_query().            
  497    Call to deprecated function node_load().           
  676    Call to deprecated function db_drop_field().       
  679    Call to deprecated function drupal_set_message().  
  689    Call to deprecated function db_query().            
  709    Call to deprecated function db_update().           
  728    Call to deprecated function db_add_field().        
  742    Call to deprecated function db_add_field().        
  744    Call to deprecated function db_query().            
  748    Call to deprecated function db_query().            
  757    Call to deprecated function db_update().           
  771    Call to deprecated function db_drop_field().       
  772    Call to deprecated function db_drop_field().       
  783    Call to deprecated function db_query().            
  804    Call to deprecated function db_query().            
  819    Call to deprecated function db_update().           
  837    Call to deprecated function db_add_field().        
 ------ --------------------------------------------------- 

 ------ ------------------------------------------------ 
  Line   webform_civicrm.module                          
 ------ ------------------------------------------------ 
  653    Call to deprecated function node_load().        
  687    Call to deprecated function system_get_info().  
  688    Call to deprecated function system_get_info().  
 ------ ------------------------------------------------ 

                                                                                                                        
 [ERROR] Found 59 errors                                                                                                
                                                                                                                        
